# Taller DYAS-Monitoreo

Taller de monitoreo y observabilidad del curso **Diseño y Arquitectura de Software** (Universidad de La Sabana).

## Integrantes

| Nombre | Correo institucional |
|---|---|
| Federico Valdez Muñoz | federicovamu@unisabana.edu.co |
| Daniel Sanabria | danielsansol@unisabana.edu.co |

## Propósito

El taller monta un stack de observabilidad sobre una tienda pequeña de dos servicios (`pedidos` e `inventario`) que corre con Docker Compose. La idea no es la lógica de la tienda, sino aprender a **ver qué pasa adentro** de un sistema distribuido a partir de los datos que produce:

- **Métricas** con Spring Boot Actuator, Micrometer y Prometheus, graficadas en Grafana.
- **Trazas distribuidas** con OpenTelemetry y Jaeger, para seguir un pedido de un servicio a otro.
- **Logs** que llevan el `traceId`, para unir el detalle de un error con su traza.

El ciclo que practicamos es: **la métrica avisa, la traza localiza y el log explica.**

## Contenido

Páginas de Federico:

- [[Arquitectura de observabilidad|Arquitectura-de-observabilidad]]
- [[Dashboard]]
- [[Traza normal|Traza-normal]]

Páginas de Daniel:

- [[Métricas]]
- [[Alertas]]
- [[Traza lenta|Trazas-lenta]]
- [[Correlación log → traza|Correlación]]

Entre los dos:

- [[Reflexión final|Reflexión-final]] (Federico: preguntas 1, 2 y 5; Daniel: preguntas 3 y 4)

## Cómo levantarlo

```bash
mvn -B verify                    # 47 pruebas en verde y BUILD SUCCESS
docker compose up -d --build     # pedidos, inventario, Prometheus, Grafana y Jaeger
docker compose run --rm k6       # tráfico durante 5 minutos
```

- Grafana: http://localhost:3000 (`admin` / `admin`)
- Prometheus: http://localhost:9090
- Jaeger: http://localhost:16686

Evidencia de que el stack levanta sano (`docker compose ps`):

![docker compose ps con todos los servicios sanos](images/compose-ps.png)
