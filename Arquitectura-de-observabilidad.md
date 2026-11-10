# Arquitectura de observabilidad

## Diagrama

Las flechas indican **quién inicia** cada comunicación.

```mermaid
flowchart LR
    subgraph cliente["Generación de tráfico"]
        k6[k6<br/>10 iteraciones/s]
    end

    subgraph app["Aplicación: imagen dyasmonitoreo/tienda:1.0"]
        ped[pedidos<br/>:8081]
        inv[inventario<br/>:8082<br/>+ simulador de fallas]
    end

    subgraph metricas["Métricas: modelo PULL"]
        prom[(Prometheus<br/>:9090<br/>series + reglas de alerta)]
    end

    subgraph trazas["Trazas: modelo PUSH"]
        jae[(Jaeger<br/>:16686 UI<br/>:4318 OTLP)]
    end

    graf[Grafana<br/>:3000<br/>dashboard aprovisionado]

    k6 -- "POST /api/pedidos<br/>GET /api/pedidos/{id}" --> ped
    k6 -- "GET /api/inventario/{producto}" --> inv
    ped -- "POST /api/inventario/{producto}/reservas<br/>+ encabezado traceparent" --> inv

    prom -. "scrape cada 5 s<br/>GET /actuator/prometheus" .-> ped
    prom -. "scrape cada 5 s<br/>GET /actuator/prometheus" .-> inv

    ped == "spans por OTLP/HTTP" ==> jae
    inv == "spans por OTLP/HTTP" ==> jae

    graf -- "consultas PromQL" --> prom
    graf -- "traza por traceId" --> jae
```

## Qué hace cada componente

**pedidos (puerto 8081).** Es la puerta de entrada de la tienda. Recibe el pedido, le pide a inventario que reserve las unidades y responde `201` si todo salió bien, `409` si no hay stock, `404` si el producto no existe o `503` si inventario falló. Además de las métricas HTTP que Spring Boot genera solo, publica una métrica de negocio propia, el contador `pedidos_total` con la etiqueta `resultado`. Para llamar a inventario usa el `RestClient.Builder` que inyecta Spring, que es el que agrega el encabezado `traceparent`; sin eso, cada servicio tendría su propia traza suelta.

**inventario (puerto 8082).** Guarda el stock en memoria y atiende dos tipos de petición: consultas de stock (que llegan directo desde k6) y reservas (que llegan desde pedidos). Publica el gauge `inventario_stock` por producto. Tiene un simulador de fallas (`/api/fallas`) que permite meter latencia o errores en caliente, y es el que usamos para disparar las alertas. Los dos servicios salen de la misma imagen; lo único que cambia es el perfil de Spring.

**Prometheus (puerto 9090).** Guarda las métricas como series de tiempo. Funciona en modo **pull**: cada 5 segundos va él mismo a `/actuator/prometheus` de cada servicio y lee lo que haya. Por eso la aplicación no necesita saber dónde está Prometheus. También evalúa las reglas de `prometheus/alertas.yml` (`TasaDeErroresAlta` y `LatenciaP95Alta`).

**Grafana (puerto 3000).** No guarda datos: es la capa de visualización. Le hace consultas PromQL a Prometheus para dibujar el dashboard y puede abrir una traza de Jaeger a partir de su `traceId`. Las fuentes de datos y el dashboard se **aprovisionan** desde archivos del repositorio (`grafana/provisioning/` y `grafana/dashboards/tienda.json`), así que el tablero queda versionado en Git y sale igual en cualquier máquina.

**Jaeger (puerto 16686 para la interfaz, 4318 para OTLP).** Recibe y muestra las trazas. Aquí el modelo es **push**: cada servicio, al terminar una operación, envía sus spans a Jaeger por OTLP sobre HTTP. Jaeger los arma en un árbol usando el `traceId` y el span padre de cada uno.

**k6.** Genera tráfico constante (10 iteraciones por segundo durante 5 minutos). En cada iteración consulta el stock, crea un pedido y, si se creó, lo consulta. Algunos pedidos piden `portatil` (sin stock) o `tablet` (no existe) para que también aparezcan respuestas 4xx. No es una prueba de carga con umbrales; solo sirve para que haya datos que mirar.

## Por qué pull para métricas y push para trazas

Una métrica es un valor acumulado (un contador, un histograma) que vive en la memoria del servicio y que se puede leer en cualquier momento, así que tiene sentido que Prometheus pase a buscarlo cuando quiera. Además, si un scrape falla, Prometheus marca el target como `DOWN`, lo que de paso sirve para saber si el servicio está vivo.

Un span, en cambio, es un evento que ocurre una sola vez y termina. Si nadie lo envía cuando termina, se pierde, por eso cada servicio lo empuja a Jaeger apenas lo cierra.
