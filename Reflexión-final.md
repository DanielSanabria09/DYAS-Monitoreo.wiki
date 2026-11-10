# Reflexión final

## 1. ¿Qué diferencia hay entre monitoreo y observabilidad? Den un ejemplo con este taller.

(Respuesta de Federico)

## 2. ¿Por qué la latencia se mide con percentiles y no con el promedio?

(Respuesta de Federico)

## 3. ¿Por qué los errores 404 y 409 no cuentan para la alerta de tasa de errores?

Porque son respuestas **correctas** de la aplicación, no fallas del sistema. Un `409` (stock insuficiente) o un `404` (el producto no existe) significan que el servicio funcionó como debía y rechazó una petición que no se podía cumplir por una razón de negocio. Los errores `5xx` sí indican que el sistema falló, y esos son los que afectan a todos los usuarios.

Los datos del taller lo muestran: durante el tráfico normal de k6, cerca del 15 % de los pedidos terminaban en `sin_stock` (7,9 %) o `producto_inexistente` (6,9 %), y las alertas seguían en **Inactive**. Si esos códigos contaran, el umbral del 5 % estaría superado todo el tiempo y la alerta estaría siempre en Firing. Una alerta que siempre suena deja de significar algo, y el equipo termina ignorándola. Por eso la alerta mide síntomas que afectan al usuario (errores 5xx) y no cada tipo de respuesta que no sea 200.

## 4. ¿Qué pasaría con las trazas si `InventarioClienteHttp` usara `RestClient.create()`?

Las trazas se cortarían. El cliente que construye Spring Boot a partir del `RestClient.Builder` inyectado agrega a cada llamada saliente el encabezado `traceparent`, que lleva el traceId de un servicio al otro. Con `RestClient.create()` la llamada funciona igual, pero **no lleva ese encabezado**. Entonces inventario no sabe que la petición viene de una traza ya iniciada y crea una traza nueva, con otro traceId.

En Jaeger aparecerían dos trazas separadas en lugar de una sola de 3 spans y dos servicios. También se rompería la correlación de logs: el traceId de los logs de pedidos y el de los logs de inventario ya no coincidirían, así que el recorrido métrica → log → traza que hicimos no se podría repetir. Por eso en la guía se recomienda usar siempre los clientes HTTP autoconfigurados.

## 5. ¿Qué tendrían que agregar a este stack para obtener la bonificación de observabilidad de la entrega 3 del proyecto?

(Respuesta de Federico)