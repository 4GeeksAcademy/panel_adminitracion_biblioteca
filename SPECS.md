# Especificación Funcional y de Interfaz

## 1. Descripción del Producto
El panel de administración de Comunitaria Bookshelf es una interfaz operativa orientada a escritorio para la bibliotecaria y personal de gestión, diseñada para supervisar el catálogo de libros, identificar quién tiene cada préstamo activo y señalizar préstamos vencidos con la menor fricción cognitiva posible; su propósito principal es centralizar consulta, seguimiento y acciones administrativas en una experiencia simple, consistente y de alta legibilidad en portátil.

## 2. Stack Tecnológico y Restricciones
- Lenguaje estructural de interfaz: HTML.
- Capa visual: Tailwind CSS consumido exclusivamente vía CDN.
- Lógica de interacción: JavaScript vanilla (sin librerías auxiliares de UI).
- Restricciones obligatorias:
  - Prohibido usar frameworks frontend.
  - Prohibido usar herramientas de build, bundlers o transpilers.
  - Prohibido incorporar dependencias que requieran compilación.
  - Arquitectura ejecutable directamente en navegador moderno de escritorio.
- Prioridad de diseño: experiencia desktop-first para portátil, con comportamiento responsivo secundario.

## 3. Objetivos Funcionales
- Visualizar inventario de libros con trazabilidad de estado de préstamo.
- Identificar de forma inmediata préstamos vencidos.
- Proveer acciones por libro con patrón contextual de baja complejidad.
- Mantener una interacción predecible y consistente para reducir errores operativos.

## 4. Especificaciones por Sección

### 4.1. Sección: Estructura de Navegación

#### Especificación 4.1.1 — Componente: Sidebar de navegación
- Contenido:
  - Identidad del panel (nombre del sistema y contexto operativo).
  - Entradas de navegación: Dashboard, Libros, Préstamos, Configuración.
  - Estado visual de sección activa.
- Comportamiento:
  - Mantiene resaltada la ruta activa durante toda la sesión.
  - Permite cambiar de sección sin recarga total de página.

#### Especificación 4.1.2 — Componente: Encabezado de sección
- Contenido:
  - Título de vista actual.
  - Texto de soporte con objetivo operacional de la vista.
  - Control de modo oscuro.
- Comportamiento:
  - Actualiza título y descriptor según la sección seleccionada.
  - Conserva alineación y jerarquía tipográfica en resoluciones de portátil.

### 4.2. Sección: Vista de Libros

#### Especificación 4.2.1 — Componente: Tabla de libros
- Contenido:
  - Columnas mínimas: Título, Autor, Categoría, Estado, Prestado a, Fecha de vencimiento, Acciones.
  - Una fila por libro con datos operativos necesarios para decisión administrativa.
- Comportamiento:
  - Orden de lectura izquierda-derecha optimizado para tareas de seguimiento.
  - Mantiene densidad visual constante para evitar saltos perceptivos entre filas.

#### Especificación 4.2.2 — Componente: Fila de tabla reutilizable
- Contenido:
  - Identidad del libro y metadatos de préstamo.
  - Indicador de estado mediante badge.
  - Botón de acciones con iconografía de tres puntos verticales.
- Comportamiento:
  - Cada fila opera de forma autónoma respecto al menú de acciones.
  - El estado visual de la fila responde a condición de préstamo vigente o vencido.

### 4.3. Sección: Acciones Contextuales por Libro

#### Especificación 4.3.1 — Componente: Dropdown de acción
- Contenido:
  - Opciones obligatorias: Ver detalle, Eliminar.
  - Estructura de menú contextual asociada a la fila de origen.
- Comportamiento:
  - Se abre al hacer clic en el botón de acciones de la fila.
  - Se cierra al hacer clic fuera del dropdown.
  - Garantiza que solo un dropdown permanezca abierto simultáneamente.

#### Especificación 4.3.2 — Componente: Modal de confirmación de eliminación
- Contenido:
  - Mensaje de confirmación con identificación inequívoca del libro.
  - Acción primaria de confirmación y acción secundaria de cancelación.
- Comportamiento:
  - Se activa únicamente desde la opción Eliminar del dropdown.
  - Bloquea acciones de fondo hasta resolución explícita.
  - Tras confirmar, elimina la fila y actualiza el estado de la vista sin recarga total.

### 4.4. Sección: Gestión de Préstamos

#### Especificación 4.4.1 — Componente: Badge de estado
- Contenido:
  - Estados mínimos: Disponible, Prestado, Vencido.
  - Semántica visual diferenciada por estado.
- Comportamiento:
  - El estado Vencido se asigna cuando la fecha de vencimiento es anterior a la fecha actual.
  - El badge se recalcula al cargar datos y al actualizar préstamos.

#### Especificación 4.4.2 — Componente: Vista de detalle de préstamo
- Contenido:
  - Datos del prestatario, fecha de préstamo, fecha de vencimiento, estado.
  - Contexto del libro seleccionado.
- Comportamiento:
  - Se abre mediante la acción Ver detalle del dropdown.
  - Presenta información en formato de lectura rápida para decisión operativa.

### 4.5. Sección: Preferencias de Visualización

#### Especificación 4.5.1 — Componente: Toggle de modo oscuro
- Contenido:
  - Control binario claro/oscuro visible en encabezado global.
  - Etiquetado funcional para evitar ambigüedad de estado.
- Comportamiento:
  - Alterna el esquema de color de toda la interfaz de forma inmediata.
  - Mantiene contraste suficiente para lectura de tabla y badges.

#### Especificación 4.5.2 — Componente: Persistencia de preferencia visual
- Contenido:
  - Estado de preferencia de tema de usuario.
- Comportamiento:
  - Conserva el modo seleccionado entre recargas de la página en el mismo navegador.
  - Recupera y aplica la preferencia antes de renderizar el contenido principal.

## 5. Inventario de Componentes Reutilizables
- Sidebar:
  - Contenedor de navegación lateral para contexto y rutas funcionales.
- Fila de tabla:
  - Unidad repetible de representación de libro y estado operativo.
- Dropdown de acción:
  - Menú contextual por fila para operaciones de detalle y eliminación.
- Modal:
  - Superficie de confirmación para acciones destructivas.
- Badge de estado:
  - Indicador compacto de estado de disponibilidad o vencimiento.
- Toggle de modo oscuro:
  - Control global de preferencia visual del panel.

## 6. Criterios de Aceptación
1. Apertura y cierre del dropdown por fila:
   - Dado un libro en la tabla, cuando el usuario hace clic en el botón de tres puntos verticales, entonces se muestra el dropdown con Ver detalle y Eliminar asociado a esa fila.
   - Y cuando el usuario hace clic fuera del dropdown, entonces el menú se cierra de inmediato.
2. Exclusividad de menú contextual:
   - Dado que existe un dropdown abierto, cuando el usuario abre el dropdown de otra fila, entonces el primer dropdown se cierra automáticamente y solo permanece abierto el segundo.
3. Marcado de préstamos vencidos:
   - Dado un préstamo cuya fecha de vencimiento es anterior a la fecha actual, cuando la vista se renderiza o actualiza, entonces el libro se muestra con badge Vencido.
4. Flujo de eliminación con confirmación:
   - Dado un dropdown abierto, cuando el usuario selecciona Eliminar, entonces se abre un modal de confirmación con el identificador del libro.
   - Y cuando el usuario confirma, entonces la fila desaparece de la tabla sin recargar la página.
5. Cambio de tema persistente:
   - Dado que el usuario activa modo oscuro, cuando recarga la página, entonces el panel conserva el tema oscuro previamente seleccionado.

## 7. Supuestos de Diseño
- El dataset de libros incluye identificador único por registro.
- Todas las fechas de préstamo se procesan con la misma zona horaria del entorno cliente.
- El volumen de registros esperado permite renderizado directo en tabla sin paginación obligatoria en la primera iteración.
