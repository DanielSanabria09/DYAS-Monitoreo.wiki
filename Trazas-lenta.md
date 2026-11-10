# Traza lenta (latencia inyectada)

Para esta sección se inyectó una latencia de 800 ms en el inventario (`latenciaMs=800`, ver la página **Alertas**):

```bash
curl -s -X POST "http://localhost:8082/api/fallas?latenciaMs=800"
curl -s http://localhost:8082/api/fallas      # {"latenciaMs":800,"tasaError":0.0}
```

## Evidencia en las métricas

<img width="1257" height="622" alt="16" src="https://github.com/user-attachments/assets/cfa6f8aa-ffe8-4d7d-a54c-040bf03986c2" />

El panel **Latencia p95** subió a cerca de 800 ms, por encima del umbral de 500 ms, y la alerta `LatenciaP95Alta` pasó a Firing. Pero la métrica sube **para los dos servicios** y no dice cuál es el culpable. Para eso se usa la traza.

## La traza en Jaeger

En Jaeger se buscó *Service* `pedidos`, *Span Name* `http post /api/pedidos` y *Min Duration* `500ms`, para que solo salieran las trazas lentas. Se abrió una de ellas:

![Traza lenta de POST /api/pedidos con 800 ms en inventario](images/traza-lenta.png)

La traza tiene los mismos **3 spans** y **2 servicios** que la [[traza normal|Traza-normal]], pero dura **805 ms** en vez de **4,8 ms**.

## En qué servicio se fue el tiempo

| Span | Servicio | Traza normal | Traza lenta |
|---|---|---|---|
| `http post /api/pedidos` (raíz) | pedidos | 4,8 ms | 805 ms |
| `http post` (llamada a inventario) | pedidos | 3,5 ms | casi 805 ms |
| `http post /api/inventario/{producto}/reservas` | inventario | 635 µs | unos 800 ms |

En la línea de tiempo, la barra azul de **inventario** ocupa prácticamente todo el ancho de la traza, igual que las dos barras naranjas de pedidos que la contienen. Eso significa:

- **El tiempo se va en inventario.** Su span dura unos 800 ms, que es justo la latencia que inyectamos. Pedidos no está lento por sí mismo: su span raíz dura 805 ms porque **está esperando** la respuesta de inventario dentro de la misma petición.
- **El trabajo propio de pedidos no cambió.** La diferencia entre el span raíz y el de inventario sigue siendo de pocos milisegundos, como en la traza normal (validar, guardar el pedido, la red entre contenedores). Todo lo que se agregó, unos 800 ms, está dentro del span de inventario.

**Conclusión:** sin trazas solo sabríamos que `POST /api/pedidos` tarda 800 ms y que la p95 de los dos servicios está alta, y podríamos pensar que el problema está en pedidos, que es el servicio que ve el cliente. La traza muestra que pedidos solo es víctima: el servicio responsable es **inventario**. Esa es la división de trabajo de las tres señales: la métrica avisa (p95 alta y alerta en Firing) y la traza localiza el servicio que la causa.

Después de la prueba se volvió a la normalidad con:

```bash
curl -s -X DELETE http://localhost:8082/api/fallas
```
