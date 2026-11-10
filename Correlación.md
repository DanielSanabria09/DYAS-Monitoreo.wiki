# Correlación de métrica, log y traza

El **traceId** une las tres señales: aparece en cada línea de log (Spring Boot agrega el bloque `[traceId-spanId]` mientras hay una traza activa) y identifica la traza en Jaeger. Con los errores activados (`tasaError=0.3`) recorrimos el camino completo.

## 1. La métrica avisa

La alerta `TasaDeErroresAlta` pasó a Firing (ver la página **Alertas**).

## 2. El log dice qué pasó

```bash
docker compose logs pedidos | grep ERROR | tail -n 3
```

Elegimos el traceId `80732edd9a13332b2b79221001fe115d` y lo buscamos en los dos servicios:

```bash
docker compose logs pedidos | grep 80732edd9a13332b2b79221001fe115d
docker compose logs inventario | grep 80732edd9a13332b2b79221001fe115d
```

Log de **pedidos**:

```
pedidos-1  | 2026-11-10T02:04:04.835Z ERROR 1 --- [pedidos] [nio-8081-exec-3] [80732edd9a13332b2b79221001fe115d-0a73dc32506f80a5] e.u.dyas.tienda.comun.ManejadorErrores   : Error al atender la solicitud: El inventario respondió 500
```

Log de **inventario**:

```
inventario-1  | 2026-11-10T02:04:04.833Z ERROR 1 --- [inventario] [nio-8082-exec-2] [80732edd9a13332b2b79221001fe115d-674680e3ccd1328f] e.u.dyas.tienda.comun.ManejadorErrores   : Error al atender la solicitud: Falla simulada en el servicio de inventario
```

<img width="1917" height="446" alt="12creo" src="https://github.com/user-attachments/assets/95f9d79e-c921-4f06-8ee6-c6ab9a90138b" />


**Interpretación:** el **traceId es el mismo** en los dos servicios (`80732edd9a13332b2b79221001fe115d`), pero el **spanId cambia** (`0a73dc32506f80a5` en pedidos y `674680e3ccd1328f` en inventario), porque cada servicio crea su propio span dentro de la misma traza. El traceId identifica la petición completa y el spanId identifica el trabajo de cada servicio. Los mensajes cuentan la historia: inventario falló primero (falla simulada) y pedidos lo registró como consecuencia (`El inventario respondió 500`).

## 3. La traza muestra el recorrido

Abrimos la traza en Jaeger con ese mismo traceId (`http://localhost:16686/trace/80732edd9a13332b2b79221001fe115d`).

<img width="1782" height="522" alt="13" src="https://github.com/user-attachments/assets/4eef7c5a-2a1c-4807-8e74-8e0b0f69ef78" />


| Span | Servicio | Duración | Qué representa |
|---|---|---|---|
| `http post /api/pedidos` | pedidos | 3,3 ms (toda la traza) | La petición recibida por pedidos (span raíz) |
| `http post` | pedidos | 2,4 ms | La llamada saliente a inventario |
| `http post /api/inventario/{producto}/reservas` | inventario | 554 µs | La petición que llegó a inventario |

La traza tiene 3 spans, 2 servicios y profundidad 3, y los tres aparecen marcados en rojo. La diferencia entre el span de la llamada saliente (2,4 ms) y el de inventario (554 µs) son unos 1,8 ms, que se van en la red y el manejo HTTP entre los dos contenedores. Los spans aparecen marcados como error porque `ManejadorErrores` registra la excepción a mano en la traza; sin eso, la traza no quedaría en rojo aunque la petición fallara.

## Conclusión del recorrido

La **métrica** avisó que algo estaba mal, el **log** explicó qué pasó en cada servicio, y la **traza** mostró el camino de esa petición. La falla nació en inventario y se propagó hacia pedidos.