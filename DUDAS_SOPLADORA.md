# Dudas y decisiones — Necesidades de la Sopladora

Boceto en `SOPLADORA.html` (Control de Producción del puesto SOPLADORA + Necesidades Sopladora). Datos de ejemplo.

## Dudas abiertas

1. **¿Previsión o solo demanda?** El boceto supone que las botellas van **por previsión**. Si van
   **solo a demanda**, la necesidad sería la de las órdenes lanzadas y desaparecería la columna Previsión.
2. **¿Cómo se combinan previsión y órdenes?** Ahora: demanda = **máx(previsión; necesidad de las órdenes)**,
   porque las órdenes consumen la previsión. Confirmar o definir otra regla (p. ej. por periodo).
3. **Fecha de necesidad:** ahora es la **fecha de inicio** de la orden de envasado. ¿Hace falta un
   margen (horas o días antes) para tener la botella a pie de línea?
4. **Stock de seguridad:** ¿se mantiene para las botellas y suma a la necesidad neta?
5. **Fabricar o comprar:** cuando un material se puede fabricar y comprar, ¿hay una preferencia o la
   decide el planificador? (La pantalla no distingue: muestra las compras abiertas y deja crear soplado.)
6. **Velocidad de la sopladora y cambios de formato:** el boceto usa 2.500 ud/h y 45 min de cambio entre
   órdenes. ¿Velocidad por botella? ¿Habrá una o varias máquinas?
7. **Relación botella ↔ material:** ahora 1 botella por unidad envasada; confirmar que sale de la lista
   de materiales (componente de la operación de llenado).

8. **Columnas de Control para soplado:** se han reutilizado *Mat.Fabricacion* para la preforma, *Stock
   Granel* para su stock y *Fecha Rotura* para la rotura sin entradas de la botella. Confirmar.

## Decisiones tomadas

- Fichero propio `SOPLADORA.html`: Control de Producción **solo con el puesto SOPLADORA** (misma cinta) y
  la pestaña **Necesidades Sopladora** con sus propias columnas.
- En la pantalla de Necesidades, selector **Apartado: Envasado / Sopladora** (en el prototipo enlaza
  `GESTION_DE_ENVASADOS.html` y `SOPLADORA.html`).
- Sin tipo de aprovisionamiento, sin *Solicitar Compra* y sin stock proyectado.
- **Dos fechas de rotura**, contra el stock de seguridad: **sin entradas** (stock, stock de seguridad y
  reservas de órdenes) y **con entradas** (además, órdenes de soplado lanzadas y pedidos de compra).
- Las órdenes de soplado se **crean en Necesidades** con fechas calculadas al final de la SOPLADORA y se
  **liberan en Control** (*Liberar Orden de Soplado*).

- Filtros por **fecha de inicio y fin** de la cinta.
- Se muestran las **órdenes lanzadas** que generan necesidad (con su fecha de inicio = fecha de necesidad)
  y los **pedidos de compra abiertos** (proveedor, cantidad pendiente y fecha de entrega).
