# PERSEIDA — Visores HTML (ejemplos)

Visores HTML **autocontenidos** (sin dependencias externas, se abren directamente en el navegador):

- `gantt-tiempo-cambio.html` — Gantt de tiempos de cambio por línea.
- `OUTPUT_PANTALLA_VENTAS.html` — Pantalla de ventas con la propuesta de carga de camiones.
- `flujos-material-multipais.html` — Flujos actual y objetivo de dos procesos de traslado, en pestañas.
- `PANTALLA_NECESIDADES_TRASLADO.html` — Pantalla de necesidades de solicitudes de traslado.
- `manuales/` — Manuales en PowerPoint: áreas de planificación (RMMDDIBE y MM02), ampliación de materiales a los centros de país y resumen del proyecto.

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

## `flujos-material-multipais.html` — Flujos de traslado (actual vs. objetivo)

Dos procesos, cada uno en su **pestaña**, con `70908810` como material de ejemplo. La pestaña se
recuerda en `localStorage`.

### Pestaña 1 · Entre países (centro `12` → `12FR`)

**Actual.** Copia manual del material (`70908810FR`) en el **centro 12**, almacén `HUFR`. La
previsión de Francia se carga sobre `70908810` en el almacén `1202`, las necesidades llegan a GPP
mezcladas con las del centro 12, se fabrica y se da de alta en el `1201`. Logística lleva en un
Excel lo que hay que mandar a Francia, hace el movimiento **311** del `1202` al `HUFR` y crea a mano
el pedido de venta y el de compra, **sin factura**. El stock sigue siendo del centro 12, así que no
hay entrada de mercancías. El pedido del cliente final entra sobre `70908810FR` contra `HUFR` y la
salida también es manual.

**Objetivo.** Material único dado de alta en el **centro de Francia** (`12FR`), previsión separada y
demanda que llega a GPP como **solped de traslado**. La conversión en **pedido de traslado**, el
**transporte** y el **traslado** con picking desde la PDA se dan **en un mismo paso**. No se
factura: se produce una **conversión de impuestos**. La mercancía entra en el `12FR` como
**entrada de mercancías** (aprovisionamiento) y el pedido del cliente final queda **un escalón por
debajo**, compensando el stock ya disponible.

### Pestaña 2 · Entre almacenes (`1202` → `12PO`)

**Actual.** El material **no se duplica**: `12PO` es un almacén más del centro `12`, sin
planificación propia. La previsión se carga sobre el almacén `1202` e incluye sin separar la del
`12PO`; las necesidades de ese almacén se llevan en un **Excel**, de donde salen a mano el camión de
traslado y el propio movimiento al `12PO`. Como sólo cambia de almacén, no hay entrada de
mercancías. Las salidas se hacen a mano a medida que entran los pedidos en el `12PO`.

**Objetivo.** Crear el **área de planificación `12_12PO`** en el centro `12`, sobre un almacén
distinto del `1202` (por ejemplo el propio `12PO`), y cargar **previsión y pedidos** contra esa área.
La necesidad sale como **solicitud de pedido de traslado** al almacén `1202`, visible en la parte
logística, y el traslado se resuelve **como en el flujo por países**: conversión a pedido,
transporte, traslado y entrada de mercancías en el `12PO`, sobre cuyo stock disponible salen los
pedidos.

### Cómo leer los diagramas

Los cuatro diagramas comparten carriles y columnas, para poder compararlos fila a fila. Ámbar
discontinuo = paso manual, verde = paso automático, caja tachada = lo que desaparece. Cada pestaña
termina con una tabla **paso a paso** y con sus **puntos a cerrar**.

## `PANTALLA_NECESIDADES_TRASLADO.html` — Necesidades de solicitudes de traslado

Diseño de la pantalla desde la que logística ve las necesidades de traslado. El alcance actual son
**sólo los traslados**; el filtro *Tipo de necesidad* deja ya sitio a los camiones de carga, que se
añadirán más adelante. Datos de **ejemplo** generados de forma reproducible en el navegador.

### Filtros

| Filtro | Qué hace |
|---|---|
| **Fecha de solicitud** (desde / hasta) | Filtra las solicitudes por su fecha. |
| **País** | Todos, España, Francia, Holanda, Bélgica o Alemania. |
| **Almacén** | Depende del país elegido (ver tabla siguiente); con *Todos* se ofrecen todos los almacenes. |
| **Material** | Código o nombre, por texto contenido. |
| **Nombre de cliente** | Se aplica a los pedidos de venta y arrastra al material. |
| **Tipo de necesidad** | *Traslados* (único activo) y *Camiones de carga*, deshabilitado. |

Un material aparece en el nivel 1 si tiene **al menos una solicitud** que cumpla fecha, país y
almacén a la vez. Los totales del nivel 1 son los de las líneas filtradas.

| País | Centro | Almacenes |
|---|---|---|
| España | `12` | `1201`, `HUB`, `12PO`, `12FV` |
| Francia | `12FR` | `HUFR` |
| Holanda | `12NL` | `HUNL` |
| Bélgica | `12BE` | `HUBE` |
| Alemania | `12DE` | `HUDE` |

### Nivel 1 — una fila por material

`Material`, `Nombre del material`, `Solicitudes` (nº), `Cant. a trasladar (UD)`, `Palets`,
`1.ª fecha de solicitud`, y a continuación las tres columnas de suministro, cada una con su ventana
de detalle:

| Columna | Qué muestra | Ventana |
|---|---|---|
| **Fabricación verificada (UD)** | Suma de la cantidad del material en órdenes pendientes de fabricar | `Orden`, `Cantidad`, `Puesto`, `Inicio`, `Fin`, `¿Antes de entrega?` |
| **Ver faltas** | ⚠ si alguna de esas órdenes tiene faltas | `Orden`, `Material`, `Nombre`, `Necesidad`, `Faltante` |
| **Pedidos de compra** | *Sí (n)* o *No* | `Pedido`, `Pos.`, `Proveedor`, `Material`, `Nombre`, `Cantidad`, `Fecha de entrega`, `Situación` |

Cierran la fila `Pedidos de venta` (nº) y `Cant. pendiente (UD)`. Las columnas ordenan al pulsar en
la cabecera. Las tres columnas de suministro son del **material** y no dependen del país o almacén
filtrados. `¿Antes de entrega?` compara el fin de la orden con la fecha de entrega más próxima del
material.

### Nivel 2 — dos pestañas

- **Necesidades de traslado:** `Solicitud`, `Pos.`, `Fecha de solicitud`, `Cantidad (UD)`, `Palets`,
  `País`, `Centro destino`, `Almacén destino`, `Stock verificado (UD)` — el stock de verificación de
  disponibilidad de esa solped, en verde si cubre la cantidad, ámbar si es parcial y rojo si es cero —,
  `F. disponibilidad` y `Estado` (Abierta / Parcial / Convertida a pedido).
- **Pedidos de venta:** `Pedido`, `Pos.`, `Cliente`, `País`, `Centro`, `Almacén`,
  `Cant. pendiente (UD)` y `Fecha de entrega`.

Cada pestaña cierra con una fila de totales y cada material recuerda la pestaña abierta.

### Generar camión de traslado

1. Cada **posición de solped** del nivel 2 tiene un check; se pueden marcar varias, también de
   materiales distintos (*Desplegar todo* ayuda). La cabecera de cada tabla marca todas las de ese
   material y la fila del nivel 1 indica cuántas lleva marcadas. Las posiciones sin palets pendientes
   salen deshabilitadas.
2. Con algo marcado aparece una barra con el nº de posiciones, palets, unidades y destino, y el botón
   **Generar camión de traslado**.
3. La ventana previa pide la **fecha del camión** (por defecto, hoy) y muestra el desglose por
   material y posición: `Material`, `Nombre`, `Solicitud`, `Pos.`, `Pdte. (pal)`,
   **`Palets en camión`** (editable), `UD / palet` y `Unidades`. Al cambiar los palets se recalculan
   las unidades (palets × UD por palet), la diferencia con lo pendiente (+/−) y los totales; una línea
   a 0 no se carga. Una barra indica la ocupación frente a **33 palets** por camión y avisa si se pasa.
4. Si lo marcado va a **varios destinos**, la ventana lo avisa y genera **un camión por destino**.
5. Al confirmar, cada posición suma los palets cargados, pasa a *Convertida* si queda cubierta o a
   *Parcial* si no, y apunta el camión en la columna `Camión` (en verde los generados en la sesión).
   Un aviso resume cada camión: número, fecha, destino, palets y unidades.

El nivel 2 de *Necesidades de traslado* suma para esto las columnas `Pdte. (pal)` (palets aún sin
camión) y `Camión`. Los datos de ejemplo se generan alrededor de la fecha de hoy y los camiones
generados no se guardan al recargar.

### Pendiente de confirmar

- **Varios destinos en una selección:** hoy se parte en un camión por destino; la alternativa es un
  único camión con varias descargas.
- **Capacidad del camión:** 33 palets, como en la pantalla de ventas; si se supera, se avisa pero se
  deja generar.
- **Centro de cada país:** `12FR`, `12NL`, `12BE` y `12DE` están puestos por coherencia con el flujo
  objetivo; sólo `12` (España) y `12FR` se han confirmado. Se cambian en la constante `PAISES`.
- **Almacén y centro de origen** de la solicitud: en el ejemplo todas salen del `1202`, por lo que no
  hay columna de origen.
- **Unidad de medida:** el ejemplo usa unidades (UD) y palets.
- **Estados de la solicitud** y **situación del pedido de compra**: son una propuesta.

Para conectar con datos reales basta sustituir `genDatos()` por la consulta correspondiente,
manteniendo la forma de los arrays `solicitudes`, `pedidos`, `ordenes`, `faltas` y `compras`.

## `manuales/` — Áreas de planificación 12_12PO y 12_12FV

Dos manuales en PowerPoint para dar de alta las áreas de planificación de los almacenes externos
12PO y 12FV del centro 12, con el material 70909518 como ejemplo y capturas reales del sistema.
Están hechos sobre la plantilla corporativa del departamento (portada, índice, barra de título con
etiqueta de sección y logotipo, Montserrat). Todas las áreas usan la clave de aprovisionamiento
especial **Z9**.

| Archivo | Para qué | Contenido |
|---|---|---|
| `Manual_RMMDDIBE_areas_planificacion.pptx` | Alta **masiva** con el programa estándar RMMDDIBE (16 diapositivas) | Requisitos, cómo abrir el programa (SA38), la pantalla por partes, las cinco pestañas, paso a paso con simulación y log, cómo completar los campos propios del área, cómo debe quedar, comprobación en MM03/MD04, 12_12FV, problemas frecuentes y resumen |
| `Manual_MM02_area_planificacion.pptx` | Alta **manual**, material a material, con MM02 (12 diapositivas) | Cuándo usar MM02 o RMMDDIBE, abrir el material, vista de planificación, añadir el área, las pestañas Planif. nec. 1, Planif. nec. 2 y Pronóst. con los valores esperados, grabar, comprobar y resumen |

Cada diapositiva lleva notas para quien la presente.

### `Manual_ampliar_material_centros_pais.pptx` — Ventas entre centros (17 diapositivas)

Cómo ampliar un material a los centros de país **12FR (HUFR), 12NL (HUNL), 12BE (HUBE) y 12DE
(HUDE)** para las ventas entre centros, con la misma lógica de traslado que las áreas de
planificación. Con la misma plantilla que los otros dos manuales y capturas del 70908810 en 12FR.

- **Circuito:** diferencia entre área de planificación (mismo centro 12, almacén externo) y centro de
  país (otro centro de la sociedad del país, traslado desde el 12 con Z9 y venta al cliente final).
- **Requisitos:** centro y almacén creados, Z9 definida en cada centro (las claves de aprovisionamiento
  especial son por centro), circuito de traslado en customizing y datos de la sociedad del país.
- **Vistas:** obligatorias (ventas org. 1 y 2, ventas datos gen./centro, compras, planificación de
  necesidades 1 y 2, datos gral. centro/almacenamiento, contabilidad 1), como en 12FR (preparación de
  trabajo, gestión de almacenes) y según el caso (cálculo de costes, pronóstico).
- **Paso a paso con MM01:** el mismo material, niveles del país nuevo y *Copiar de* 12FR (no del 12,
  que fabrica); después se cambian almacenes, grupo de compras, plazo de tránsito, ventas y precio.
- **Datos del centro** pantalla a pantalla con 12FR: clase de aprovisionamiento F con Z9, almacenes
  HUFR, estrategia Z1, compensación 2 (60/7), verificación 02, lote y caducidad.
- **Diferencias** frente al centro 12 y por país, comprobación (MM03, MD04, MMBE), problemas
  frecuentes y resumen.

### `Resumen_proyecto_traslados.pptx` — Resumen del proyecto (5 diapositivas)

Presentación corta, con la misma plantilla corporativa, para explicar el proyecto de una vez:

1. **Portada.**
2. **Qué cambia:** hoy (copia del material por país, demanda mezclada en el 1202, Excel y traslados a
   mano) frente al objetivo (un solo material, demanda por destino, solicitud de traslado y traslado en
   un paso con PDA), sin factura: conversión de impuestos.
3. **Cómo funciona:** los cinco pasos comunes (demanda, solicitud con Z9, camión, traslado, pedido de
   cliente) y los dos caminos: áreas de planificación 12_12PO y 12_12FV (RMMDDIBE / MM02) y centros de
   país 12FR, 12NL, 12BE y 12DE (MM01 copiando de 12FR).
4. **Pantalla de necesidades de traslado:** captura del diseño con filtros, nivel de material, nivel de
   solicitudes y generación de camiones.
5. **Qué está hecho y qué falta:** entregables y próximos pasos.

Cada diapositiva lleva notas para quien la presente.
