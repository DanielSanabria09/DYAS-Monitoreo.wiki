# Alertas: ciclo completo Inactive → Pending → Firing → Inactive

Las reglas están en `prometheus/alertas.yml` y las evalúa Prometheus de forma periódica. Una regla pasa a **Pending** cuando su condición empieza a cumplirse, y a **Firing** cuando se sigue cumpliendo durante todo el tiempo mínimo definido en `for` (30 s en `TasaDeErroresAlta`). Ese tiempo evita que un pico de pocos segundos dispare una alerta. Probamos las dos reglas, `TasaDeErroresAlta` y `LatenciaP95Alta`, con el generador de tráfico k6 activo y sin modificar ninguna regla.

## 1. Estado inicial: Inactive

<img width="1811" height="435" alt="5" src="https://github.com/user-attachments/assets/3696ec07-1bb8-4f82-b1c4-27cd352763f1" />


Con el sistema sano, las dos reglas están en **Inactive (2)**.

## 2. Alerta de errores

Activamos errores en el inventario: el 30 % de sus operaciones falla con `500`.

```bash
curl -s -X POST "http://localhost:8082/api/fallas?tasaError=0.3"
```

Respuesta: `{"latenciaMs":0,"tasaError":0.3}`

**Pending:** la condición ya se cumple, pero todavía no pasa el tiempo mínimo.

<img width="1616" height="377" alt="6" src="https://github.com/user-attachments/assets/0d7c9a9b-68f5-43a9-8251-a3ef6b52bde1" />


**Firing:** la condición se mantuvo durante todo el `for`. Hay dos instancias (`Firing (2)`), una por servicio, porque la regla agrupa por `application`.

<img width="1587" height="392" alt="7" src="https://github.com/user-attachments/assets/8ad87b1f-a305-42f2-bcaf-5443614feebf" />


En el mismo intervalo, el panel **Tasa de errores 5xx** del dashboard superó la línea roja del 5 % tanto para `inventario` como para `pedidos`.

<img width="1602" height="790" alt="8" src="https://github.com/user-attachments/assets/d6da73ef-0e14-41a1-a682-b9e7dd75abc2" />


**Por qué sube también pedidos:** pedidos no falla por sí mismo, sino porque responde 503 cuando inventario no está disponible. La falla se propaga hacia arriba.

## 3. Alerta de latencia

Cambiamos los errores por latencia: cada operación de inventario tarda 800 ms.

```bash
curl -s -X POST "http://localhost:8082/api/fallas?latenciaMs=800"
```

Respuesta: `{"latenciaMs":800,"tasaError":0.0}`. Cada llamada a `/api/fallas` reemplaza la configuración completa, así que al enviar solo `latenciaMs` la tasa de errores vuelve a 0.

`LatenciaP95Alta` en **Pending** (mientras `TasaDeErroresAlta` todavía seguía en Firing):

<img width="1651" height="442" alt="14" src="https://github.com/user-attachments/assets/38917551-a446-4ac8-8b66-1828309806d1" />


Las dos alertas en **Firing**:

<img width="1702" height="421" alt="15" src="https://github.com/user-attachments/assets/c31256d7-5f4e-4dd8-92c2-1cbf2a60c8b6" />


El panel **Latencia p95** subió a cerca de 800 ms, por encima de la línea roja de 500 ms:


<img width="1312" height="647" alt="16" src="https://github.com/user-attachments/assets/4e600be0-9a11-4aca-93df-76c8b8cf7878" />


**Lectura:** la latencia no tumba el servicio, pero degrada la experiencia, y por eso existe una regla distinta que vigila el p95 y no solo los errores. Pedidos también se enlentece porque espera la respuesta de inventario dentro de la misma petición.

## 4. Regreso a la normalidad

```bash
curl -s -X DELETE http://localhost:8082/api/fallas
```

Respuesta: `{"latenciaMs":0,"tasaError":0.0}`. Después de uno o dos minutos las dos reglas vuelven a **Inactive**: la ventana `[1m]` de las consultas tarda un rato en "olvidar" los datos anteriores.

<img width="1547" height="407" alt="18" src="https://github.com/user-attachments/assets/5476fb1a-aec6-4d7b-a776-cf9ef52f28e4" />


## Resumen del ciclo

| Fase | Qué hicimos | Estado |
|---|---|---|
| Inicio | Sistema sano | Inactive |
| Errores | `tasaError=0.3` | Pending → Firing |
| Latencia | `latenciaMs=800` | Pending → Firing |
| Fin | `DELETE /api/fallas` | Inactive |