# Traza normal en Jaeger

Búsqueda en Jaeger (http://localhost:16686) con k6 generando tráfico: *Service* `pedidos`, *Span Name* `http post /api/pedidos`, **Find Traces**. Se abrió una de las trazas encontradas:

![Traza de POST /api/pedidos con 3 spans de pedidos e inventario](images/traza-normal.png)

La traza tiene **3 spans** de **2 servicios** (Services 2, Depth 3, Total Spans 3), y todos comparten el mismo `traceId`. Duró **4,8 ms** en total.

## Qué es cada span

| # | Span | Servicio | Qué representa | Padre |
|---|---|---|---|---|
| 1 | `http post /api/pedidos` | pedidos | La petición que llegó a pedidos desde k6. Es el **span raíz**: empieza cuando entra la petición y termina cuando pedidos responde. Su duración es lo que percibe el cliente. | ninguno |
| 2 | `http post` | pedidos | La llamada **saliente** que hace pedidos a inventario con `RestClient` para reservar las unidades. Mide el tiempo desde que pedidos envía la petición hasta que recibe la respuesta. | span 1 |
| 3 | `http post /api/inventario/{producto}/reservas` | inventario | La misma reserva, pero vista **desde adentro** de inventario: desde que le llega la petición hasta que responde. | span 2 |

## Cómo se lee

- **Por qué el span 3 es hijo del span 2 si está en otro servicio.** Cuando pedidos hace la llamada, el `RestClient` le agrega el encabezado `traceparent` con el `traceId` y el id del span 2. Inventario lee ese encabezado y crea su span como hijo. Si el cliente HTTP se creara con `RestClient.create()` en vez del builder de Spring, la llamada funcionaría igual, pero en Jaeger saldrían dos trazas sueltas.

- **Dónde se va el tiempo.** El span raíz (4,8 ms) incluye todo: el trabajo propio de pedidos más la llamada a inventario. La llamada a inventario (span 2) tomó **3,5 ms**, unas tres cuartas partes del total. El 1,3 ms restante es trabajo de pedidos: recibir y validar la petición, guardar el pedido y armar la respuesta.

- **Diferencia entre el span 2 y el span 3.** Los dos miden la misma reserva, pero desde lados distintos: pedidos la vio durar 3,5 ms e inventario solo **635 µs**. Los casi **2,9 ms** de diferencia no son trabajo de inventario, sino lo que se va en abrir la conexión, enviar la petición por la red entre contenedores y leer la respuesta. En la línea de tiempo se ve claro: la barra de inventario es corta y queda en medio de la barra larga de la llamada. O sea, en una traza normal **reservar el stock es barato y lo que más pesa es la comunicación entre servicios**. Esto ya sirve como argumento de diseño: cada llamada remota tiene un costo fijo, aunque el otro servicio responda rápido.

- **Etiquetas.** Al hacer clic en un span se ven sus etiquetas, por ejemplo `method=POST`, `status=201`, `uri` y, en el span 2, la URL completa a la que se llamó (`http.url`).

- **Lo que no aparece.** No hay trazas de `/actuator/prometheus` ni de `/actuator/health`, aunque Prometheus y Docker los consultan cada pocos segundos. `TrazasConfig` las filtra antes de enviarlas para no llenar Jaeger de ruido.

Esta traza es la **línea base**. En la página [[Traza lenta|Trazas-lenta]], Daniel compara con una traza tomada con 800 ms de latencia en inventario, y ahí se ve que el tiempo extra cae justo en el span 3.
