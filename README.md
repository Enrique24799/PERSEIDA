# PERSEIDA — Visores HTML (ejemplos)

Visores HTML **autocontenidos** (sin dependencias externas, se abren directamente en el navegador):

- `gantt-tiempo-cambio.html` — Gantt de tiempos de cambio por línea.
- `OUTPUT_PANTALLA_VENTAS.html` — Pantalla de ventas con la propuesta de carga de camiones.
- `GESTION_DE_ENVASADOS.html` — Control de Producción + Necesidades (MTS / MTO / Reproceso).
- `SOPLADORA.html` — Control de Producción del puesto SOPLADORA + Necesidades de la sopladora (boceto).

## `gantt-tiempo-cambio.html` — Gantt de tiempo de cambio (líneas internas)

Muestra los tiempos de cambio de las líneas internas.

## Características

- **Una fila por línea (puesto de trabajo).** A diferencia de la herramienta original, al
  cambiar de turno la programación **no salta a una fila nueva**: continúa en la misma línea.
  Los turnos se indican con bandas de color suaves y líneas discontinuas (M = mañana 06–14,
  T = tarde 14–22, N = noche 22–06).
- **Dos tipos de cambio:** Cambio de producto (azul) y Cambio de formato (verde). La anchura de
  cada barra equivale a su duración en minutos.
- **Filtros:**
  - **Sección:** Todas / Cosmética / Higiene.
  - **Puesto de trabajo (línea):** Todos o una línea concreta (la lista se actualiza según la sección).
  - **Tiempo de cambio:** Todos / Cambio de producto / Cambio de formato.
- **Zoom In / Zoom Out**, **Actualizar** y **Reiniciar**.

## Origen de los datos

| Dato | Origen |
|------|--------|
| Asignación de líneas a sección (Cosmética / Higiene) | Pestañas de las capturas |
| `Código`, `C.Prod` (Cambio de producto, min), `C.Form` (Cambio de formato, min) | Tabla `prLinea / prCodLinea / prCambioProducto / prCambioFormato` |
| Eventos de cambio sobre la línea de tiempo | **Datos de ejemplo** generados de forma reproducible para la semana del 15/06/2026 |

Líneas que aparecen en la pestaña de sección pero **no** en la tabla → valores de ejemplo:
`ESTUCHAD`, `LENCAJAD`, `MONTMANU` (marcadas con `ej:true` en el código). `LCOLONIA` figura en la
tabla y se ha clasificado como Cosmética.

Para conectar con datos reales basta sustituir el array `LINES` y la función `genEvents()` del
`<script>` por la consulta correspondiente.

## `OUTPUT_PANTALLA_VENTAS.html` — Pantalla de ventas (propuesta de carga)

Salida del algoritmo que propone en qué camión se carga cada pedido-posición. Los datos son de
**ejemplo** y el algoritmo se simula en el propio navegador, de modo que la fecha y el modo
cambian el resultado de forma realista.

### Parámetros (para ejecutar el algoritmo)

- **Fecha de propuesta de carga.**
- **Disponibilidad:** *Solo stock* (solo usa stock real) o *Stock + planificado* (usa también la
  producción planificada → aparecen propuestas de tipo *Fabricación* y baja el backlog).
- Botón **Ejecutar algoritmo**.

### Campos de la tabla

`Id_Camión`, `Estado` (Completo / Parcial / **Backlog**), `Destino`, `Fecha propuesta de carga`,
`Tipo de propuesta` (Stock / Fabricación), `Pedido`, `Posición`, `Material`, `Nombre material`,
`Fecha de entrega`, `Fecha disponible`, `Stock real / planificado`, `Cliente`, `Cantidad (palets)`,
`Volumen total camión` y `Peso total camión`.

Si el algoritmo **no** propone carga para un pedido-posición, su estado es **Backlog** y el
`Id_Camión` queda vacío. Las posiciones de un mismo camión se agrupan: los datos del camión y los
totales de volumen/peso se muestran una sola vez por camión.

Para conectar con datos reales basta sustituir `MATERIALS` / `genDemanda()` por los datos reales y,
si procede, `runAlgo()` por la llamada al algoritmo real.

## `GESTION_DE_ENVASADOS.html` — Necesidades (MTS / MTO / Reproceso)

La pestaña **Necesidades** reproduce la pantalla de necesidades de GPP (previsión **MTS** y una línea
por pedido **MTO**) e integra en la **misma rejilla** las necesidades de **reproceso**, para no tener
otra pantalla de necesidades.

- **Cinta como GPP:** fechas, *Stock Crítico*, *Agrupar*, *Ocultar Pedidos ya Planificados*, filtro de
  puesto + *Todos*, y *Detalle / Crear Fabricación / Crear Fabricación Futura* (estos son demo).
- **Nuevo — Tipo de Necesidad:** *Todas · Producto Terminado · ♻ Reproceso* (con contadores;
  **Producto Terminado** marcado por defecto; MTS / MTO se filtran por la columna *Estrategia*).
- **Nuevo — Crear Orden Reproceso** en Operaciones.
- **Rejilla:** columnas de GPP + columnas nuevas (marcadas con ★): *Tipo Necesidad*, *Planificado*,
  *Fecha / Línea 1ª Planif.* y *Stock Bloqueado*. Por material salen sus filas MTS/MTO y, detrás, una
  fila de **Reproceso** (Pedido y Nombre Cliente vacíos; cantidad = stock bloqueado reprocesable
  pendiente).
- **Detalle al desplegar (como GPP):**
  - **MTS / MTO:** tabla *Forecast* (Material, Forecast, Fecha Forecast, Centro, Área Planificación) y
    tabla *Stock* (Centro, Área Planificación, Material, Stock).
  - **Reproceso:** una tabla con una fila por **lote + motivo**: check, *Lote*, *Motivo*, *Stock Bloqueado* y *Ubicación* (la matrícula, en el tooltip). Se pueden marcar motivos
    de **varios lotes** (y de varios materiales): se crea **una orden por lote**.
- **Motivos:** por ahora **todos los motivos de bloqueo son reprocesables**. Como no se sabe qué
  operación corresponde a cada motivo, las operaciones y sus cantidades se eligen **a mano**.
- **Flujo de reproceso (las órdenes se crean en Necesidades):** se marcan los motivos de uno o varios
  lotes → *Crear Orden Reproceso* → pop-up **Crear Órdenes de Reproceso**: **Orden k de N**, una por
  lote; *Crear orden* crea la actual y pasa a la siguiente sin salir del pop-up. En cada orden:
  - **Línea** (cualquier puesto). La orden va **siempre al final de la línea** elegida.
  - **Operaciones** de la hoja de ruta (vienen **sin marcar**) y su **cantidad**, ambas a mano: p. ej.
    5 ud. de estuchado y 3 de etiquetado del mismo lote. La cantidad es obligatoria y no puede superar el
    stock seleccionado del lote. Los componentes se marcan con su operación.
  - Al terminar (o al cerrar), las órdenes creadas se muestran seleccionadas en Control.
  - Cada orden se inserta en *Control de Producción* en su posición con **inicio y fin calculados**:
    inicio = fin de la última orden de la línea; **duración = suma de las cantidades de sus
    operaciones / velocidad del material en sus órdenes de envasado normales** (cantidad planificada /
    horas). El pop-up muestra la velocidad, la duración y cuántas órdenes se retrasarán.
  - Si hubiera órdenes posteriores en la línea, se retrasarían la duración del reproceso (marca «+N min»
    en *Inicio Previsto* de Control). Al ir siempre al final de la línea, normalmente no hay ninguna.
- **Control de Producción:** la orden de reproceso solo se **libera** (*Liberar Orden de Reproceso*).
  Estados: *Orden creada → Orden liberada*. Los motivos incluidos quedan marcados con el nº de orden y
  no se pueden volver a seleccionar.
- **Stock:** al reprocesar, el stock pasa de bloqueado a libre, así que descuenta solo de la necesidad
  MTS / MTO; la pantalla no lo resta aparte.

Datos: las filas MTS/MTO de los materiales `70910xxx` son las de la captura de GPP; el resto (materiales
de Control de Producción, detalle de forecast / stock, stock bloqueado, hojas de ruta) son **de
ejemplo**: la pantalla es un diseño de funcionamiento.

## `SOPLADORA.html` — Sopladora (boceto)

La sopladora es una máquina nueva que sopla **botellas**, que son **componentes** de otros materiales
(se pueden fabricar y comprar). Boceto suponiendo que van **por previsión**; datos de ejemplo.

**Pestaña Control de Producción** — la misma cinta que Envasado, solo con el puesto **SOPLADORA**, y el
botón nuevo **Liberar Orden de Soplado** (*Orden creada → Orden liberada*). Columnas como en Envasado:
*Ord.Fab.Sap* = orden de soplado, *Mat.Fabricacion* = preforma, *Stock Granel* = stock de la preforma y
*Fecha Rotura* = rotura sin entradas de la botella (en rojo si es anterior al fin de la orden).

**Pestaña Necesidades Sopladora** — selector **Apartado** (*📦 Envasado · 🫙 Sopladora*), como en la pantalla
de Necesidades de GPP: *Envasado* abre las Necesidades de `GESTION_DE_ENVASADOS.html`, que tiene el mismo
selector para volver aquí. Además: fechas *Inicio / Final*, *Stock Crítico* (solo botellas con
necesidad neta o rotura), búsqueda, *Detalle* y **Crear Orden Soplado**. Una fila por botella:

- Material, Descripción, Puesto, Grupo Planif, Stock Libre, Stock Seguridad.
- **Previsión** (fecha en el rango), **Nec. Órdenes Lanzadas** = reservas de las órdenes de envasado con
  **fecha de inicio** en el rango, **Fecha 1ª Necesidad**.
- **Compras Pendientes** (pedidos abiertos con entrega hasta la fecha final; los retrasados siguen
  pendientes) y **Fecha 1ª Entrega**; **Soplado Planificado** (pendiente de las órdenes de soplado
  lanzadas que terminan en el rango).
- **Necesidad Neta** = máx(Previsión; Nec. órdenes) + Stock seguridad − Stock libre − Compras − Soplado.
- **Fecha Rotura sin Entradas:** primera fecha en que *stock libre − reservas de órdenes* queda por
  debajo del *stock de seguridad*.
- **Fecha Rotura con Entradas:** igual, sumando las **órdenes de soplado lanzadas** (en su fecha de fin)
  y los **pedidos de compra** (en su fecha de entrega; los retrasados, hoy).
- **Detalle al desplegar:** *Previsión*, *Órdenes lanzadas que generan necesidad* (con **Fecha Inicio =
  fecha de necesidad**), *Pedidos de compra abiertos* (**Proveedor**, **Cant. Pendiente**, **Fecha
  Entrega**) y *Órdenes de soplado lanzadas*.
- **Crear Orden Soplado:** una orden por botella marcada, con la necesidad neta como cantidad
  (editable). Se planifican **al final de la SOPLADORA**, una tras otra (cambio de 45 min, 2.500 ud/h en
  el boceto), y se crean en Control de Producción con sus fechas, donde se liberan.

Dudas abiertas en `DUDAS_SOPLADORA.md`.
