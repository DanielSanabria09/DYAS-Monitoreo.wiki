# Reflexión final

## 1. ¿Qué diferencia hay entre monitoreo y observabilidad? Den un ejemplo con este taller.

El **monitoreo** vigila cosas que ya sabemos que hay que vigilar: se define de antemano qué medir y a partir de qué valor avisar. Responde preguntas conocidas, como "¿hay más del 5% de errores?" o "¿la p95 pasó de 500 ms?".

La **observabilidad** es la capacidad de entender **por qué** el sistema se comporta así a partir de los datos que produce, incluso ante una falla que nadie anticipó y para la que no había una alerta. No se trata de tener más gráficas, sino de que el sistema deje suficiente información (métricas con etiquetas, trazas y logs unidos por el `traceId`) para poder hacerle preguntas nuevas sin cambiar el código.

En el taller, las dos reglas de `prometheus/alertas.yml` son **monitoreo**: cuando inventario empieza a fallar, `TasaDeErroresAlta` pasa a Firing y avisa que algo anda mal. Pero la alerta salta para pedidos **y** para inventario, así que no dice cuál es el culpable ni por qué. Ahí entra la **observabilidad**: en Grafana se ve en *Pedidos por resultado* que aparecen pedidos `error_inventario`; en Jaeger, la traza de un pedido fallido muestra que el error nace en el span de inventario y que pedidos solo lo propaga con un `503`; y con el `traceId` de esa traza se encuentra en los logs la línea `ERROR` con el mensaje exacto. Ninguna de esas preguntas estaba escrita como alerta, y aun así se pudieron responder con los datos que ya producía el sistema.

En resumen, el monitoreo me dice **que** algo está mal y la observabilidad me deja descubrir **qué** y **dónde**.

## 2. ¿Por qué la latencia se mide con percentiles y no con el promedio?

Porque el promedio **esconde a los usuarios a los que les fue mal**, que son justo los que importan cuando se habla de latencia.

Un ejemplo: de 100 pedidos, 90 tardan 20 ms y 10 tardan 1.500 ms porque inventario está lento.

- Promedio: (90 × 20 + 10 × 1.500) / 100 = **168 ms**. Con un objetivo de 500 ms, parece que todo está bien.
- p95: si se ordenan los 100 tiempos, el valor en la posición 95 cae dentro del grupo lento, así que la p95 es **1.500 ms**. Uno de cada diez clientes espera un segundo y medio.

Además, el promedio de 168 ms no le pasa a nadie: ningún pedido tardó eso. La latencia casi nunca tiene una distribución simétrica, porque tiene una "cola" de peticiones lentas (pausas del recolector de basura, un servicio vecino lento, reintentos), y unas pocas muy lentas mueven el promedio sin mostrar el problema real.

Los percentiles responden algo concreto y verificable: "el 95% de las peticiones tardó menos de X". Por eso los SLO se escriben así y por eso la alerta `LatenciaP95Alta` usa la p95. En el taller la p95 se **calcula** con `histogram_quantile` a partir de los buckets del histograma, lo que tiene otra ventaja: los buckets de varias instancias se pueden sumar y después sacar el percentil, cosa que no se puede hacer bien con percentiles ya calculados ni con promedios.

## 3. ¿Por qué los errores 404 y 409 no cuentan para la alerta de tasa de errores?

Porque son respuestas **correctas** de la aplicación, no fallas del sistema. Un `409` (stock insuficiente) o un `404` (el producto no existe) significan que el servicio funcionó como debía y rechazó una petición que no se podía cumplir por una razón de negocio. Los errores `5xx` sí indican que el sistema falló, y esos son los que afectan a todos los usuarios.

Los datos del taller lo muestran: durante el tráfico normal de k6, cerca del 15 % de los pedidos terminaban en `sin_stock` (7,9 %) o `producto_inexistente` (6,9 %), y las alertas seguían en **Inactive**. Si esos códigos contaran, el umbral del 5 % estaría superado todo el tiempo y la alerta estaría siempre en Firing. Una alerta que siempre suena deja de significar algo, y el equipo termina ignorándola. Por eso la alerta mide síntomas que afectan al usuario (errores 5xx) y no cada tipo de respuesta que no sea 200.

## 4. ¿Qué pasaría con las trazas si `InventarioClienteHttp` usara `RestClient.create()`?

Las trazas se cortarían. El cliente que construye Spring Boot a partir del `RestClient.Builder` inyectado agrega a cada llamada saliente el encabezado `traceparent`, que lleva el traceId de un servicio al otro. Con `RestClient.create()` la llamada funciona igual, pero **no lleva ese encabezado**. Entonces inventario no sabe que la petición viene de una traza ya iniciada y crea una traza nueva, con otro traceId.

En Jaeger aparecerían dos trazas separadas en lugar de una sola de 3 spans y dos servicios. También se rompería la correlación de logs: el traceId de los logs de pedidos y el de los logs de inventario ya no coincidirían, así que el recorrido métrica → log → traza que hicimos no se podría repetir. Por eso en la guía se recomienda usar siempre los clientes HTTP autoconfigurados.

## 5. ¿Qué tendrían que agregar a este stack para obtener la bonificación de observabilidad de la entrega 3 del proyecto?

Nuestro proyecto es **Orderflow Analytics**, una sola aplicación Spring Boot 2.7 con arquitectura hexagonal y H2 embebida, que se levanta con Docker Compose. Ya tiene una parte adelantada: incluye `spring-boot-starter-actuator` y `micrometer-registry-prometheus`, expone `/actuator/prometheus` y activa el histograma de `http.server.requests`. Lo que falta es lo siguiente:

1. **Prometheus en el `docker-compose.yml`**, con un `prometheus.yml` cuyo target sea `app:8080` y `metrics_path: /actuator/prometheus`. Hay que verificar en *Status → Targets* que quede en **UP**.
2. **Grafana aprovisionado desde el repositorio**: copiar las carpetas `grafana/provisioning` y `grafana/dashboards` del taller y armar un dashboard con **throughput**, **tasa de error 5xx** y **latencia p95** ligados a **nuestro SLO del Corte 2** (p95 ≤ 500 ms para crear pedido y para el panel de analítica, y ≤ 300 ms para avanzar pedido y dividir la cuenta), con la línea del umbral dibujada en cada panel.
3. **Al menos una métrica de negocio propia** con Micrometer. Por ejemplo, un `Counter` de pedidos creados por estado y un `Gauge` de ingredientes por debajo del stock mínimo, que tiene sentido porque la trazabilidad del inventario es uno de los retos del proyecto.
4. **Reglas de alerta** en Prometheus, como en el taller: tasa de error 5xx > 5% y p95 de `crear_pedido` > 500 ms durante 30 s.
5. **Trazas en Jaeger que pasen por al menos dos componentes.** Como el proyecto es un solo servicio y está en Spring Boot 2.7, no sirve el `spring-boot-starter-opentelemetry` del taller (que es de Spring Boot 4). La opción más sencilla es el **agente Java de OpenTelemetry** (`-javaagent:opentelemetry-javaagent.jar` en el Dockerfile) apuntando por OTLP a Jaeger. El agente instrumenta solo las peticiones HTTP y las consultas JDBC, así que la traza de "crear pedido" mostraría el span HTTP de la API y, como hijos, los spans de las consultas a la base de datos.
6. **Logs con `traceId`**: con el agente, el `traceId` se puede agregar al patrón de log. Si se quiere ir por la vía de logs centralizados, habría que agregar Loki (o Elasticsearch/OpenSearch) para poder buscarlos.

Con los puntos 1 a 5 se cubre la opción de "métricas con un tablero ligado al SLO"; el punto 6 es la alternativa de logs centralizados. Lo importante es que todo quede **en el repositorio** (configuración de Prometheus, dashboard JSON y reglas), para que se levante con un `docker compose up` sin pasos manuales, igual que en este taller.