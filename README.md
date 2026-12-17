# PERSEIDA — Visores HTML (ejemplos)

Visores HTML **autocontenidos** (sin dependencias externas, se abren directamente en el navegador):

- `gantt-tiempo-cambio.html` — Gantt de tiempos de cambio por línea.
- `OUTPUT_PANTALLA_VENTAS.html` — Pantalla de ventas con la propuesta de carga de camiones.
- `GESTION_DE_ENVASADOS.html` — Control de Producción + Necesidades (MTS / MTO / Reproceso).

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
  **Producto Terminado** marcado por defecto; MTS / MTO se filtran por la columna *Estrategia*) y
  *Solo motivos reprocesables*.
- **Nuevo — Crear Orden Reproceso** en Operaciones.
- **Rejilla:** columnas de GPP + columnas nuevas (marcadas con ★): *Tipo Necesidad*, *Planificado*,
  *Fecha / Línea 1ª Planif.* y *Stock Bloqueado*. Por material salen sus filas MTS/MTO y, detrás, una
  fila de **Reproceso** (Pedido y Nombre Cliente vacíos; cantidad = stock bloqueado reprocesable
  pendiente).
- **Detalle al desplegar (como GPP):**
  - **MTS / MTO:** tabla *Forecast* (Material, Forecast, Fecha Forecast, Centro, Área Planificación) y
    tabla *Stock* (Centro, Área Planificación, Material, Stock).
  - **Reproceso:** una tabla con una fila por **lote + motivo**: check, *Lote*, *Motivo* (con la operación
    que falta), *Stock Bloqueado* y *Ubicación* (la matrícula, en el tooltip). Se pueden marcar motivos
    de **varios lotes** (y de varios materiales): se crea **una orden por lote**.
- **Motivos reprocesables:** maestro de ejemplo `MOTIVO_REPROCESO` (motivo → operación que falta, p. ej.
  *SIN ETIQUETA → ETIQUETADO*). Los demás (cuarentenas, KO calidad, robo, recuento…) se ocultan salvo
  que se desactive *Solo motivos reprocesables*.
- **Flujo de reproceso (las órdenes se crean en Necesidades):** se marcan los motivos de uno o varios
  lotes → *Crear Orden Reproceso* → pop-up **Crear Órdenes de Reproceso** (como *Crear Ordenes de
  Envasado*): **Orden k de N**, una por lote, navegando con ◀ ▶ sin salir del pop-up. En cada orden:
  - **Línea** (cualquier puesto) y **Encadenar**: tras una orden de fabricación del material en esa
    línea (sin cambio de formato) o *al final de la línea*. También se preselecciona desde *Planificado*
    con *♻ Crear orden a continuación*.
  - **Operaciones** de la hoja de ruta (vienen **sin marcar**) con su **cantidad editable**: p. ej. 5 ud.
    de estuchado y 3 de etiquetado del mismo lote. Al marcar una operación se propone la cantidad de
    los motivos que la piden (SIN ESTUCHE → ESTUCHADO) o, si no, todo lo seleccionado del lote; no puede
    superar el stock seleccionado del lote. Los componentes se marcan con su operación.
  - **Crear orden** crea la actual y pasa a la siguiente; con **Creación agrupada**, *Crear todas* crea
    todas las pendientes. Al cerrar, las órdenes creadas se muestran seleccionadas en Control.
  - Cada orden se inserta en *Control de Producción* en su posición con **inicio y fin calculados**
    (inicio = fin de la orden anterior en la secuencia; fin = inicio + duración estimada sobre la suma de
    las cantidades de sus operaciones).
- **Control de Producción:** la orden de reproceso solo se **libera** (*Liberar Orden de Reproceso*).
  Estados: *Orden creada → Orden liberada*. Los motivos incluidos quedan marcados con el nº de orden y
  no se pueden volver a seleccionar.

Datos: las filas MTS/MTO de los materiales `70910xxx` son las de la captura de GPP; las de los
materiales de Control de Producción, el detalle de forecast / stock, el stock bloqueado, las hojas de
ruta y la duración del reproceso (`CADENCIA_REP_UD_H`) son **de ejemplo**. No se desplazan las
órdenes posteriores de la línea.
