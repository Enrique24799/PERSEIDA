# Dudas y decisiones — Necesidades de la Sopladora

Boceto en `GESTION_DE_ENVASADOS.html` (pestaña Necesidades → Apartado **Sopladora**). Datos de ejemplo.

## Dudas abiertas

1. **¿Previsión o solo demanda?** El boceto supone que las botellas van **por previsión**. Si van
   **solo a demanda**, la necesidad sería la de las órdenes lanzadas y desaparecería la columna Previsión.
2. **¿Cómo se combinan previsión y órdenes?** Ahora: demanda = **máx(previsión; necesidad de las órdenes)**,
   porque las órdenes consumen la previsión. Confirmar o definir otra regla (p. ej. por periodo).
3. **Fecha de necesidad:** ahora es la **fecha de inicio** de la orden de envasado. ¿Hace falta un
   margen (horas o días antes) para tener la botella a pie de línea?
4. **Stock de seguridad:** ¿se mantiene para las botellas y suma a la necesidad neta?
5. **Fabricar o comprar:** cuando un material se puede fabricar y comprar, ¿hay una preferencia o la
   decide el planificador? ¿Lo de *Solicitar Compra* se hace en GPP o en SAP?
6. **Velocidad de la sopladora** y si habrá una o varias máquinas (el boceto usa *SOPLADORA 1* a
   4.000 ud/h). ¿Las órdenes de soplado van a Control de Producción como otra línea?
7. **Relación botella ↔ material:** ahora 1 botella por unidad envasada; confirmar que sale de la lista
   de materiales (componente de la operación de llenado).

## Decisiones tomadas

- Las necesidades de la sopladora van en la **pantalla de Necesidades**, en un **apartado propio** con
  sus propias columnas, no mezcladas con Envasado.
- Filtros por **fecha de inicio y fin** de la cinta.
- Se muestran las **órdenes lanzadas** que generan necesidad (con su fecha de inicio = fecha de necesidad)
  y los **pedidos de compra abiertos** (proveedor, cantidad pendiente y fecha de entrega).
