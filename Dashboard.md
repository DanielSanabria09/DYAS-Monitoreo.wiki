# Dashboard en Grafana

Dashboard **Tienda - Observabilidad** con k6 generando tráfico (10 iteraciones por segundo durante 5 minutos, de 22:41 a 22:47). Las capturas se tomaron **después** de recrear el stack con `docker compose down -v` y `docker compose up -d --build`.

![Fila de tráfico HTTP (método RED)](images/dashboard-1.png)

![Panel nuevo y métricas de negocio](images/dashboard-2.png)

![Fila de JVM (método USE)](images/dashboard-3.png)

El dashboard no se arma a mano: Grafana lo carga al arrancar desde `grafana/dashboards/tienda.json`. Por eso el panel que agregamos se guardó en ese archivo y no solo en la interfaz.

## Fila 1: Tráfico HTTP (método RED)

Las tres primeras gráficas son el método RED: **R**ate, **E**rrors y **D**uration. Todas excluyen `/actuator`, porque si no, los scrapes de Prometheus y los healthchecks de Docker se contarían como tráfico.

| Panel | Consulta | Cómo se lee |
|---|---|---|
| **Peticiones por segundo** | `sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[1m]))` | Throughput de cada servicio. `rate(...[1m])` convierte el contador, que solo crece, en peticiones por segundo promediadas en el último minuto. Con k6 por defecto, inventario recibe unas 20 por segundo (la consulta de stock de k6 y la reserva que hace pedidos) y pedidos un poco menos, porque solo consulta el pedido cuando se creó (los de `portatil` y `tablet` no se crean). |
| **Tasa de errores 5xx** | peticiones con `status=~"5.."` divididas entre el total, por servicio | Fracción de peticiones que fallaron por culpa del servidor. Los 404 y 409 de la tienda no cuentan, porque son errores del cliente y no fallas del servicio. La línea roja marca el umbral del 5% que usa la alerta `TasaDeErroresAlta`. El `or ... * 0` hace que se dibuje 0 en vez de "No data" cuando no hay errores. |
| **Latencia p95** | `histogram_quantile(0.95, sum by (application, le) (rate(http_server_requests_seconds_bucket{...}[1m])))` | El 95% de las peticiones tardó menos que este valor. Se calcula a partir de los buckets del histograma (por eso en `application.properties` se activa `percentiles-histogram`). La línea roja está en 500 ms, el umbral de `LatenciaP95Alta`. En condiciones normales queda en pocos milisegundos. |
| **Peticiones por endpoint y código de estado** | `sum by (application, method, uri, status) (rate(...))` | Desglosa el tráfico por servicio, método, ruta y código HTTP. Aquí se ven las series 201, 404 y 409 que produce k6 a propósito. |
| **Peticiones por endpoint de inventario** (panel nuevo) | ver abajo | |

## Panel nuevo: Peticiones por endpoint de inventario

```promql
sum by (uri) (rate(http_server_requests_seconds_count{application="inventario", uri!~"/actuator.*"}[1m]))
```

Filtra solo el servicio `inventario`, quita los endpoints de Actuator y agrupa por `uri`, que es la **plantilla** de la ruta (`/api/inventario/{producto}`) y no la ruta concreta (`/api/inventario/teclado`). Por eso salen pocas series aunque haya varios productos.

La segunda captura corresponde a la prueba de persistencia: después del `down -v` y el `up`, el panel sigue en el dashboard y muestra datos del tráfico nuevo.

Con k6 corriendo, las dos series quedan en **10 peticiones por segundo** cada una:

- `/api/inventario/{producto}`: las consultas de stock que k6 hace **directo** a inventario.
- `/api/inventario/{producto}/reservas`: las reservas que llegan **desde pedidos**, una por cada pedido que se intenta crear.

En la gráfica solo se ve la línea amarilla (reservas) porque la verde (consultas) tiene exactamente el mismo valor y queda tapada debajo. Que valgan lo mismo tiene sentido: cada iteración de k6 hace una consulta de stock y un pedido, y cada pedido genera una reserva, incluso los que terminan en 404 o 409. En el panel de arriba, "Peticiones por endpoint y código de estado", se ve el desglose: unas 9 consultas por segundo con `200` más algunas con `404` suman las 10.

Este panel sirve para saber de dónde viene la carga de inventario. Si la línea de reservas sube y la de consultas no, el que está presionando a inventario es pedidos y no los clientes directos. Cuando Daniel cambia el simulador aparece también `/api/fallas`.

Para que el panel no se pierda, se agregó a `grafana/dashboards/tienda.json` en la fila de tráfico. `docker compose down -v` borra los contenedores y los volúmenes, así que si el panel solo se hubiera guardado en la interfaz de Grafana, habría desaparecido.

### Lo que muestran las capturas

- **Peticiones por segundo:** inventario se estabiliza en **20 req/s** y pedidos en unas **18,5 req/s**. Pedidos queda un poco por debajo porque los pedidos de `portatil` y `tablet` no se crean y por eso no se consultan después.
- **Tasa de errores 5xx:** se queda en **0%** durante toda la prueba. Los 404 y 409 que provoca k6 no cuentan como fallas del servicio. La escala rara del eje (hasta 10000%) es porque Grafana no tiene valores distintos de cero con qué ajustarla.
- **Latencia p95:** al principio pedidos marca unos **28 ms**, y en pocos minutos baja a unos **7 ms**; inventario baja de unos 6 ms a unos **2 ms**. Esa caída inicial es el **calentamiento de la JVM**: al arrancar, Java interpreta el código y, a medida que se ejecuta, el compilador JIT lo optimiza y las cachés se llenan. Por eso no conviene medir rendimiento justo después de levantar un servicio. Pedidos siempre tarda más que inventario porque su tiempo incluye la llamada a inventario. Todo queda muy por debajo del umbral de 500 ms.

## Fila 2: Métricas de negocio (propias)

Estas métricas no las genera Spring Boot: las escribimos en el código porque solo el equipo sabe qué importa del negocio.

| Panel | Consulta | Cómo se lee |
|---|---|---|
| **Pedidos por resultado (por minuto)** | `sum by (resultado) (increase(pedidos_total[1m]))` | Cuántos pedidos terminaron como `confirmado`, `sin_stock` o `producto_inexistente` en el último minuto. Si se activan errores en inventario aparece `error_inventario`. `increase` da el número de pedidos en la ventana, que es más fácil de leer que un valor por segundo. En la captura: unos **500 confirmados por minuto** y unos **50** de cada uno de `sin_stock` y `producto_inexistente`. Cuadra con k6: son 600 pedidos por minuto, y `portatil` y `tablet` son 2 de los 13 productos que elige al azar (1/13 de 600 ≈ 46). |
| **Stock del inventario** | `inventario_stock` | Gauge con las unidades disponibles de cada producto. Teclado y mouse arrancan en 50.000 (sus líneas quedan casi encimadas), audífonos en 30.000 y monitor en 20.000. Durante la prueba bajan poco a poco, y se ve que la pendiente para justo cuando k6 termina. Portátil se queda en 0, y por eso sus pedidos terminan en `sin_stock`. |

## Fila 3: JVM (método USE)

Miran el **recurso** (la máquina virtual de Java) y no las peticiones.

| Panel | Consulta | Cómo se lee |
|---|---|---|
| **Memoria heap usada** | `sum by (application) (jvm_memory_used_bytes{area="heap"})` | Memoria del heap de cada servicio. Lo normal es una forma de serrucho: sube mientras se crean objetos y baja de golpe cuando pasa el recolector de basura. Si los mínimos del serrucho suben sin parar, hay una posible fuga de memoria. En la captura los dos servicios oscilan entre unos 20 y 64 MiB con caídas regulares, que es lo normal. Después de la prueba la memoria de pedidos sube despacio sin caer, simplemente porque todavía no le ha tocado pasar al recolector. |
| **Uso de CPU del proceso** | `process_cpu_usage` | Fracción de CPU que usa el proceso (de 0 a 1). Sirve para ver si un aumento de latencia viene de que el servicio está saturado. Con el tráfico de k6 cada servicio usa entre 1% y 6% de CPU, y al terminar la prueba vuelven a casi 0%: la tienda está lejos de saturarse. |
