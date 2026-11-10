# Traza lenta (latencia inyectada)

Para esta sección se inyectó una latencia de 800 ms en el inventario (`latenciaMs=800`, ver la página **Alertas**). Evidencia de la lentitud en las métricas:

<img width="1257" height="622" alt="16" src="https://github.com/user-attachments/assets/cfa6f8aa-ffe8-4d7d-a54c-040bf03986c2" />


El panel **Latencia p95** subió a cerca de 800 ms, por encima del umbral de 500 ms, y la alerta `LatenciaP95Alta` pasó a Firing.

**Cómo se identifica el servicio responsable con trazas:** en Jaeger se abre una traza de `POST /api/pedidos` y se compara la duración de sus spans. El span `http post /api/pedidos` de pedidos incluye al span de `inventario`, por lo que, con latencia inyectada, casi todo el tiempo de la traza se concentra en el span de inventario. Sin trazas solo se sabe que la petición fue lenta, pero no en cuál de los dos servicios se perdió el tiempo.

