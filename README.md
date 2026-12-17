# PERSEIDA — Visores HTML (ejemplos)

Visores HTML **autocontenidos** (sin dependencias externas, se abren directamente en el navegador):

- `gantt-tiempo-cambio.html` — Gantt de tiempos de cambio por línea.
- `OUTPUT_PANTALLA_VENTAS.html` — Pantalla de ventas con la propuesta de carga de camiones.
- `GESTION_DE_ENVASADOS.html` — Control de Producción + Necesidades de Reproceso.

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

## `GESTION_DE_ENVASADOS.html` — Necesidades de Reproceso

Muestra los materiales con stock bloqueado a los que les falta alguna operación de la orden
(etiquetado, estuchado…) para preparar su reproceso.

- **Jerarquía:** nivel 1 *material* (puesto de trabajo, estrategia, 1ª planificación, planificado,
  stock bloqueado) → nivel 2 *lote* (cada lote se bloquea con sus propios motivos) → nivel 3
  *motivo de bloqueo* → nivel 4 *matrícula / ubicación*.
- **Necesidades Reproceso → Generar Línea.** Se marcan los motivos de **un único lote**, se eligen
  las operaciones y componentes de la hoja de ruta y se **genera una línea** en *Control de
  Producción*, todavía **sin nº de orden ni fechas**.
- **Encadenar tras una orden de fabricación.** Por defecto la línea se coloca **a continuación de una
  orden de fabricación del mismo material**, en su misma línea (sin cambio de formato). Se elige en
  el pop-up de operaciones (*Encadenar*) o desde el desglose **Planificado** con *♻ Generar línea a
  continuación*. También puede dejarse *sin encadenar* (en el puesto del material).
- **Control de Producción → Crear Orden de Reproceso.** Sobre las líneas de reproceso seleccionadas
  se asigna el nº de orden y se **calculan inicio y fin**: inicio = fin de la orden anterior de la
  secuencia (la de fabricación encadenada o el reproceso anterior); sin encadenar = fin de la última
  orden del puesto. Después la orden se **libera** (*Liberar Orden de Reproceso*).
- Estados: *Línea reproceso* → *Orden creada* → *Orden liberada*. El desglose *Planificado* muestra
  los reprocesos detrás de su orden; los motivos incluidos quedan marcados (nº de orden o «línea sin
  orden») y no se pueden volver a seleccionar.
- La duración es una **estimación de ejemplo** (`CADENCIA_REP_UD_H`); con datos reales vendría de los
  tiempos de la hoja de ruta. No se desplazan las órdenes posteriores de la línea.
