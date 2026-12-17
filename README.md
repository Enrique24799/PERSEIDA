# PERSEIDA — Visores HTML (ejemplos)

Visores HTML **autocontenidos** (sin dependencias externas, se abren directamente en el navegador):

- `gantt-tiempo-cambio.html` — Gantt de tiempos de cambio por línea.
- `OUTPUT_PANTALLA_VENTAS.html` — Pantalla de ventas con la propuesta de carga de camiones.
- `NECESIDADES_ENVIO_UNIFICADA.html` — Propuesta GPP: necesidades de traslado y de venta en una sola
  pantalla, desde la que se generan y editan los camiones, más la pantalla de Camiones de solo consulta.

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

## `NECESIDADES_ENVIO_UNIFICADA.html` — Necesidades de envío unificadas + Camiones (propuesta GPP)

Prototipo navegable con dos pantallas enlazadas (pestañas superiores). Datos de **ejemplo**; el
estado vive en memoria (al recargar se reinicia).

### 1 · Necesidades de envío (Traslado + Venta)

Une la pantalla de *necesidades de camiones de traslado*, el popup *Ver detalle* de necesidades de
envío y el alta de camiones normales (*Nuevo* en la pantalla de camiones).

- **Filtros:** fecha (solicitud / entrega), **Tipo** (Venta / Traslado, *Venta* por defecto; sin
  opción *Todos*), país, almacén y destino / cliente (sus listas dependen del tipo), material,
  *Solo con disponibilidad* e *Incluir ya asignadas a camión*. Al cambiar de tipo se quita la
  selección.
- **Dos vistas:**
  - **Por material:** una fila por material con las necesidades del tipo elegido (pedidos o
    solicitudes, UD, palets, 1.ª fecha), la *Demanda* del otro tipo como contexto (UD traslado o
    UD pedidos) y la previsión, **Stock total** del material (suma de almacenes; el desglose sale
    al pasar el ratón), fabricación y cobertura. Al desplegar: pestañas *Pedidos de venta* /
    *Necesidades de traslado*, *Previsión*, *Fabricación planificada*, *Faltas* y *Pedidos de compra*
    (lo que antes estaba en el popup *Ver detalle*).
  - **Por destino:** una fila por cliente (venta) o país · centro/almacén (traslado), con nº de
    líneas, palets pendientes y camiones estimados (33 palets/camión). Sustituye a la búsqueda por
    cliente del alta de camiones.
- **Disponibilidad por línea** con el mismo código de colores que hoy (stock verificado / fecha
  disponible ≤ fecha / con faltas / fecha disponible > fecha), más:
  - **Verif. disp.:** stock total + fabricación terminada hasta la fecha de la necesidad, menos lo
    ya reservado por las necesidades anteriores.
  - **Faltante UD** = Verif. disp. − cantidad de la necesidad (rojo si falta, verde si cubre) y
    **Faltante pal.** (palets que faltan, redondeados hacia arriba, o palets completos que sobran).

  El stock y la fabricación se reparten por fecha entre **todas** las necesidades, de traslado y de
  venta, aunque en pantalla se vea solo un tipo.
- **Selección** de líneas (o de un material/destino completo) → **Generar camión**: modal con la
  fecha del camión, agrupación (*un camión por destino/cliente* o *un camión por tipo*), división
  automática si se superan 33 palets, datos del transporte (tipo de camión, coste, muelle,
  matrículas, conductor, teléfono, comentarios) y edición de palets ↔ unidades por línea.
  Traslado y venta siempre van en camiones distintos.
- **Añadir a camión ▾:** añade la selección a un camión *Pte. cargar* del mismo tipo (primero los
  del mismo destino).
- **Camiones del día:** lista de los camiones de la fecha elegida. Solo los *Pte. cargar* se pueden
  **editar** (líneas, cantidades, fecha y datos del transporte) o **anular** (las cantidades vuelven
  a quedar pendientes). La columna *En camión* de cada línea enlaza con su camión.

### 2 · Camiones (solo consulta)

- Sin *Nuevo / Editar / Borrar*: solo se visualizan los camiones y su **estado**
  (Pte. cargar, En carga, Cargado, Albaranado, Anulado), con columna **Tipo** (Traslado / Venta),
  filtros de fechas y tipo, buscador y leyenda de estados clicable (filtra por estado).
- Al desplegar un camión se ven sus líneas (pedido/solicitud, entrega SAP, cliente/destino,
  material, dirección, *unidades x de y*, palets).
- **Editar en Necesidades** (o doble clic) lleva a la pantalla 1 con el editor abierto, solo si el
  camión está *Pte. cargar*. **Avanzar estado (demo)** simula el avance que haría el almacén.

Para conectar con datos reales basta sustituir `MATS`, `RAW_T`, `RAW_V` y los camiones de ejemplo
por las consultas correspondientes, y `saveEditor()` / `anularTruck()` por las llamadas al backend.
