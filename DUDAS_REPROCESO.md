# Dudas y decisiones — Necesidades / Órdenes de reproceso

Notas recogidas en `ESPECIFICACION_FUNCIONAL_REPROCESO.docx` (apartados 9 y 10). El prototipo
(`GESTION_DE_ENVASADOS.html`) es un **diseño de funcionamiento**; los datos son de ejemplo.

## Dudas abiertas

1. **¿Una orden de reproceso por lote o varios lotes del mismo material en una orden?**
   Ahora: **una orden por lote**. Pendiente de confirmar si se quiere poder agrupar varios lotes del
   mismo material en una sola orden.

2. **¿Sobre qué cantidad se calcula la duración?**
   Ahora: sobre la **suma de las cantidades de las operaciones** de la orden (5 ud. de estuchado + 3 de
   etiquetado = 8 ud.) a la velocidad del material. Confirmar si es así o si las unidades que llevan
   varias operaciones deben contar una sola vez.

## Decisiones tomadas

- **Posición:** la orden de reproceso va **siempre al final de la línea** elegida en el pop-up (sin
  encadenar tras la orden de fabricación del material).
- **Órdenes posteriores:** si al insertar un reproceso hubiera órdenes posteriores en la línea, **se
  retrasan** la duración del reproceso (al ir al final de la línea, normalmente no hay ninguna).
- **Duración:** sale de la **velocidad del material en sus órdenes de envasado normales**.
- **Motivos:** por ahora **todos los motivos son reprocesables**. Como no se sabe qué operación
  corresponde a cada motivo, las **operaciones y cantidades se seleccionan a mano** en la orden.
- **Necesidad MTS / MTO:** el reproceso no se resta aparte; al reprocesar, el stock pasa de bloqueado a
  libre y descuenta solo.
- **Órdenes desde Necesidades:** las órdenes de reproceso se crean en la pantalla de Necesidades, con las
  operaciones ya informadas y las fechas de inicio y fin calculadas al insertarse en Control de
  Producción. En Control solo se liberan.
- **Varias órdenes a la vez:** se pueden seleccionar varios lotes y crear varias órdenes sin salir del
  pop-up (una por lote), eligiendo la línea en cada una. Sin creación agrupada ni navegación ◀ ▶.
- Fuera de alcance (solo diseño): significado del color rosa de la columna Pedido de GPP y datos reales
  del detalle de Forecast y Stock.
