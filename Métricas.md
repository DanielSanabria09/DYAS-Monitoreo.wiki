# Métricas con Prometheus (consultas PromQL)

Prometheus recolecta las métricas con el modelo **pull**: cada pocos segundos hace un `GET` a `/actuator/prometheus` de cada servicio. La aplicación solo publica sus métricas y no necesita saber dónde está Prometheus. Las consultas se escriben en PromQL.

## 1. Targets en UP

Antes de consultar nada comprobamos que Prometheus lograra leer los dos servicios de la tienda (`pedidos` e `inventario`, job `tienda`).

<img width="1642" height="592" alt="1" src="https://github.com/user-attachments/assets/6eaf73a5-ecfb-441c-914c-2f5edbb5f862" />


**Interpretación:** los dos servicios aparecen en **UP** (`2 / 2 up`), así que el último scrape funcionó. Cada lectura tardó unos 7 ms, es decir, publicar métricas casi no le cuesta nada a la aplicación. El job `prometheus` (1/1 up) es Prometheus leyéndose a sí mismo y no forma parte de la tienda.

## 2. Consulta 3: peticiones por segundo (la R de RED)

```
sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[1m]))
```

<img width="1695" height="482" alt="2" src="https://github.com/user-attachments/assets/36df2ec2-f004-4371-9254-b4ef3834b265" />


| application | Resultado |
|---|---|
| inventario | 20,0 peticiones/s |
| pedidos | 18,7 peticiones/s |

**Interpretación:** en el último minuto, `inventario` atendió unas 20 peticiones por segundo y `pedidos` unas 18 o 19. El contador crudo solo crece y por sí solo no dice nada, por eso se consulta con `rate`, que lo convierte en una velocidad por segundo. El filtro `uri!~"/actuator.*"` deja fuera las peticiones que hace Prometheus mismo, que si no inflarían el resultado con tráfico que no es de usuarios. Los dos valores son parecidos porque cada pedido pasa por los dos servicios: `pedidos` recibe el `POST` y llama a `inventario` para reservar.

## 3. Consulta 5: tasa de errores (la E de RED)

```
sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*", status=~"5.."}[1m])) / sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[1m]))
```

Esta consulta se ejecutó con el simulador de fallas activo (`tasaError=0.3` en inventario). Sin errores 5xx no hay series que dividir y devuelve "Empty query result".

<img width="1585" height="500" alt="9" src="https://github.com/user-attachments/assets/2950a7a2-7a10-46b7-88b9-790fd7914445" />


| application | Resultado | Porcentaje |
|---|---|---|
| inventario | 0,33 | 33 % |
| pedidos | 0,185 | 18,5 % |

**Interpretación:** es la fracción de peticiones que terminan en error 5xx. En `inventario` es cercana al 30 % que configuramos (la diferencia sale de que es una muestra aleatoria de un minuto). En `pedidos` el error no nace ahí: cuando la reserva en inventario falla, pedidos responde 503. Para ver quién es la causa y quién el síntoma agrupamos también por excepción:

```
sum by (application, status, exception) (rate(http_server_requests_seconds_count{status=~"5.."}[1m]))
```

<img width="1612" height="467" alt="10" src="https://github.com/user-attachments/assets/5bfc5ceb-c8a5-4ea1-8855-01ee013e28d0" />


| application | exception | status | req/s |
|---|---|---|---|
| inventario | FallaSimuladaException | 500 | 6,44 |
| pedidos | InventarioNoDisponibleException | 503 | 2,93 |

El 500 de inventario es la **causa raíz** (la falla que simulamos) y el 503 de pedidos es el **síntoma** que se propaga hacia arriba.

## 4. Consulta 6: latencia p95 (la D de RED)

```
histogram_quantile(0.95, sum by (application, le) (rate(http_server_requests_seconds_bucket{uri!~"/actuator.*"}[1m])))
```

<img width="1657" height="470" alt="3" src="https://github.com/user-attachments/assets/46b39875-c5cd-4071-a89f-f8a6361b8c6f" />


| application | Resultado (segundos) | Equivale a |
|---|---|---|
| inventario | 0,00099 | ≈ 1 ms |
| pedidos | 0,00509 | ≈ 5 ms |

**Interpretación:** el p95 es el valor por debajo del cual queda el 95 % de las peticiones. En inventario, el 95 % tardó menos de 1 ms, y en pedidos menos de 5 ms. Se usa p95 y no el promedio porque el promedio esconde los casos lentos. El resultado viene en segundos y es una estimación: Prometheus la interpola a partir de los buckets del histograma. `pedidos` es más lento porque su tiempo incluye la espera de la respuesta de `inventario` dentro de la misma petición.

## 5. Consulta 7: métrica de negocio (pedidos por resultado)

```
sum by (resultado) (increase(pedidos_total[5m]))
```

<img width="1571" height="492" alt="4" src="https://github.com/user-attachments/assets/1355660e-5b88-472b-b335-b18bccb0cbc3" />


| resultado | Pedidos en 5 min (aprox.) | Porcentaje |
|---|---|---|
| confirmado | 1683 | 85,2 % |
| sin_stock | 155 | 7,9 % |
| producto_inexistente | 137 | 6,9 % |

**Interpretación:** esta métrica no la genera Spring Boot: es un `Counter` que escribió el equipo en `PedidoService`. De cada 100 pedidos, unos 85 se confirman y unos 15 fallan por causas de negocio (no hay stock o el producto no existe). Los valores tienen decimales porque `increase` extrapola el crecimiento del contador a toda la ventana de 5 minutos. En ese momento no aparecía la serie `error_inventario`, que solo nace cuando inventario falla de verdad.