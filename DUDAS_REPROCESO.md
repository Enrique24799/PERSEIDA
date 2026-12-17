# Dudas abiertas — Necesidades / Órdenes de reproceso

Notas para el documento Word que se pedirá más adelante. Cada duda indica cómo está resuelto ahora
en el prototipo (`GESTION_DE_ENVASADOS.html`).

1. **¿Una orden de reproceso por lote o varios lotes del mismo material en una orden?**
   Ahora: **una orden por lote** (decisión provisional). Pendiente de confirmar si se quiere poder
   agrupar varios lotes del mismo material en una sola orden.

2. **¿Se desplazan las órdenes siguientes de la línea al insertar un reproceso?**
   Ahora: no. La orden de reproceso se inserta con su inicio y fin calculados, pero las órdenes
   posteriores de la línea no se retrasan, por lo que pueden solaparse.

3. **Duración del reproceso.**
   Ahora: estimación de ejemplo (cadencia fija sobre la suma de las cantidades de las operaciones,
   mínimo 30 min). Debería salir de los tiempos de la hoja de ruta.

4. **Maestro de motivos reprocesables.**
   Ahora: lista de ejemplo que relaciona cada motivo con la operación que falta (p. ej. SIN ETIQUETA →
   ETIQUETADO). Hay que validar qué motivos son reprocesables y su operación.

5. **¿El stock reprocesable descuenta de la necesidad neta de MTS / MTO?**
   Ahora: solo se muestra, no descuenta del cálculo de necesidades de GPP.

6. **Significado del color rosa de la columna Pedido en GPP.**
   Ahora: se copia de la captura en las filas de GPP; en el resto se interpreta como «sin planificar».

7. **Datos del detalle MTS / MTO (Forecast y Stock).**
   Ahora: valores de ejemplo (centro 12, área de planificación 12, stock 0, fecha de forecast dentro
   del rango). Hay que conectarlo con los datos reales de GPP.
