# GEMINI.md — Avante Consultores (Registro & Custodia Documental)

Contexto técnico y reglas de trabajo para el proyecto **Registro & Custodia Documental de Avante Consultores**. Todo cambio debe respetar las decisiones cerradas de diseño, las invariantes técnicas y las reglas de verificación y documentación descritas aquí.

---

## 1. Decisiones Cerradas de Diseño (No revertir sin permiso explícito)

1. **Arquitectura Single-File & Espejo Byte-a-Byte**:
   - Toda la aplicación (HTML, CSS, JS y dataset embebido) reside en un único archivo autocontenido (`index.html`), sin `package.json`, bundler ni paso de compilación, pensado para servirse en GitHub Pages e incrustarse vía `<iframe>` en Google Sites.
   - `inventario_archivadores.html` es un espejo idéntico (mismo SHA-256) de `index.html`. Cualquier modificación funcional, visual o de datos debe aplicarse de forma idéntica a ambos archivos salvo autorización explícita para desacoplarlos.
2. **Identidad Visual Corporativa (Modo "Operate", cero estética SaaS genérica)**:
   - Estética inspirada en archivo físico contable/notarial peruano (papel actuario, filetes de libro mayor, vinilo azul noche y oro bruñido).
   - **Prohibido**: tarjetas grises flotantes genéricas, degradados de marketing en títulos, radios de curvatura exagerados, flechas decorativas (`➔`, `→`) en resúmenes, sombras difusas coloreadas sin desplazamiento y textos en mayúsculas sostenidas para etiquetas informativas.
   - **Tema dual (`html[data-theme="light" | "dark"]`, clave `ARCHIVADORES_THEME`)**:
     - Claro (defecto): `--canvas: #FAF8F5`, `--surface: #FFFFFF`, `--surface-warm: #F3EFE7`, `--ink-primary: #0D1627`, `--ink-secondary: #334155`, `--ink-tertiary: #475569`, `--gold: #B38622`, `--sidebar-bg: #0C1424`, `--kraft-box: #B87B2E`.
     - Oscuro: `--canvas: #090F1B`, `--surface: #10192A`, `--surface-warm: #17233B`, `--ink-primary: #F8F5EE`, `--ink-secondary: #A0B0CB`, `--ink-tertiary: #6E7F9B`, `--gold: #DFB15B`, `--sidebar-bg: #070B14`, `--kraft-box: #DFB15B`.
   - **Tipografía y Cifras**: `Newsreader` (serif display/títulos/monograma `A`/KPIs) + `Plus Jakarta Sans` (cuerpo y tablas), manteniendo `font-variant-numeric: tabular-nums` en folios, años, bancos, métricas y tablas de etiquetas.
   - **Geometría y Materialidad**: radios contenidos (`--radius-sm: 4px`, `--radius-md: 8px`, `--radius-lg: 12px`), planitud actuaria basada en filetes (`1px solid var(--rule-fine)`), filete lateral de empresa (`.spine-edge-rule`), ojal metálico de extracción en lomos (`.spine-card::after`), cintillo kraft en cajas (`.kraft-seal-tape`) y soporte `@media (prefers-reduced-motion: reduce)`.
3. **Layout Dual, Módulos Separados y Vistas**:
   - Selector de módulo separado en `.module-selector-bar` (dentro de `.top-masthead`) que alterna entre **Archivadores** (`activeModule = 'archivadores'`) y **Hojas Legalizadas** (`activeModule = 'membretadas'`).
   - Panel lateral (`aside.app-sidebar`, `320px`, colapsable en `<= 1024px`) con búsqueda, filtros y contadores en vivo por módulo (`#sidebarFiltersArchivadores` / `#sidebarFiltersMembretadas`) + lienzo principal (`main.app-main`) con franja de métricas (`ledger-summary-strip`), barra de chips activos, barra de selección masiva y barra flotante (`#floatingBulkBar` en Archivadores).
   - Vistas en **Archivadores**: **Tabla** (`table`), **Fichas / Lomos** (`cards`) y **Cajas Almacén** (`boxes`). Vistas en **Hojas Legalizadas**: **Fichas Notariales** (`cards`, `.folio-block-card` con sello `ZIP #` en esquina) y **Tabla** (`table`).
4. **Reglas de Dominio, Datos y Exportación**:
   - Vocabulario formal de auditoría peruana (*Folio*, *Compras y Bancos*, *SUNAT*, *Custodia*). El alias técnico `"CyB"` debe traducirse a `"Compras y Bancos"` en búsqueda y normalizarse al filtrar/editar/guardar.
   - Ubicaciones estándar de archivadores: `'Izquierda'`, `'Derecha'`, `'Encima'`, `'Almacén'` (más tolerancia visual para `'Almacen'`). Mover un archivador fuera de `'Almacén'` limpia obligatoriamente `item.caja = ''`. En Hojas Legalizadas, la ubicación inicial es `'Estante Izquierdo'`.
   - No inventar ni recortar registros reales de `INITIAL_DATA` ni `INITIAL_MEMBRETADA_DATA`.
   - Exportación CSV contextual por módulo con **UTF-8 BOM (`\uFEFF`)** y saltos `\r\n` para apertura directa en Microsoft Excel sin corrupción de tildes ni `"ñ"`.
   - Dos generadores PDF con vista previa en vivo (`window.open` + fallback `#printableLabelArea` para `<iframe>` en Google Sites): etiquetas de cajas (`boxLabelModal`: `a4`, `a5`, `compact`) y carátulas de sobres para hojas legalizadas (`caratulaModal`: `a5`, `postit` `10x15 cm`, `a4`) con `ZIP #` discreto en la esquina superior derecha y `@page` explícito en impresión emergente.
   - Persistencia en `localStorage` (`STORAGE_KEY` y `STORAGE_MEMBRETADAS_KEY`) + sincronización compartida con Firebase Realtime Database (`FIREBASE_DB_URL` `/archivadores.json` y `FIREBASE_MEMBRETADAS_URL` `/membretadas.json`), serializada por sus banderas `isSyncing*` / `pending*`. No alterar estos contratos sin permiso.

---

## 2. Reglas Obligatorias de Trabajo

### 2.1 Actualización Sincronizada de Documentación
- Ante **cualquier cambio funcional, visual, de esquema, de persistencia/red o arquitectónico**, es obligatorio actualizar **`GEMINI.md` y `README.md`** (y `DESIGN.md` / `PRODUCT.md` si cambia una decisión de diseño o producto) **en la misma tarea**, antes de responder.
- Nunca documentar como activo algo que está desconectado o roto; reflejar siempre el estado real del código y mantener sincronizados `index.html` e `inventario_archivadores.html`.
- Mantener `GEMINI.md` por debajo del límite de **24,000 bytes** (objetivo <= 18 KB).

### 2.2 Verificación Local Antes de Responder
Antes de dar por terminada cualquier tarea, ejecutar las verificaciones locales aplicables y reportar únicamente salidas observadas tras la última edición:
1. **Paridad espejo**: comprobar que `index.html` e `inventario_archivadores.html` comparten hash SHA-256 idéntico (`Get-FileHash index.html, inventario_archivadores.html -Algorithm SHA256`).
2. **Validación sintáctica y de datos**: extraer el `<script>` de `index.html` y verificar sintaxis JS con `node --check` y parseo válido de `INITIAL_DATA`.
3. **Tamaño de reglas**: confirmar que `(Get-Item GEMINI.md).Length -lt 24000`.
4. **Verificación en navegador (si hubo cambios en HTML/CSS/JS)**: servir el directorio raíz por HTTP estático (`python -m http.server`) y probar en navegador carga inicial, cambio de tema, las 3 vistas (`table`, `cards`, `boxes`), filtros (`CyB`, cajas), alta/edición/traslado masivo, exportación CSV e impresión de etiquetas sin errores de consola. Si una tarea fue solo documental o no se ejecutó prueba en navegador, indicarlo explícitamente.

---

## 3. Mapa de Archivos del Workspace

| Archivo | Rol | Enlace |
|---|---|---|
| `index.html` | Aplicación principal autocontenida (12,065 líneas) | [index.html](./index.html) |
| `inventario_archivadores.html` | Espejo SHA-256 idéntico de `index.html` | [inventario_archivadores.html](./inventario_archivadores.html) |
| `CARATULAS_PDF/` | Carátulas A5 listas para imprimir (7 individuales + 1 combinado) | [CARATULAS_PDF](./CARATULAS_PDF) |
| `README.md` | Documentación de usuario, interfaz técnica e invariantes | [README.md](./README.md) |
| `DESIGN.md` | Sistema visual, tokens de color, tipografía y Do/Don'ts | [DESIGN.md](./DESIGN.md) |
| `PRODUCT.md` | Contexto operativo, personas, propósito y accesibilidad | [PRODUCT.md](./PRODUCT.md) |
| `2026-12-12_DRIFT_REPORT.md` | Reporte base de desfase doc-a-código usado para alinear `README.md` | [2026-12-12_DRIFT_REPORT.md](./2026-12-12_DRIFT_REPORT.md) |

---

## 4. Contexto Técnico Completo (`index.html`)

### 4.1 Constantes, Dataset (`INITIAL_DATA`) y Tablas de Mapeo
- `STORAGE_KEY = 'ARCHIVADORES_INVENTORY_DATA_V3'` (`saveData()` escribe también a `'ARCHIVADORES_INVENTORY_DATA_V1'`; `fetchFromFirebase()` solo actualiza `STORAGE_KEY`).
- `STORAGE_MEMBRETADAS_KEY = 'ARCHIVADORES_MEMBRETADA_DATA_V1'`.
- `THEME_KEY = 'ARCHIVADORES_THEME'` (`'light' | 'dark'`).
- `FIREBASE_DB_URL = 'https://inventario-abd41-default-rtdb.firebaseio.com/archivadores.json'`.
- `FIREBASE_MEMBRETADAS_URL = 'https://inventario-abd41-default-rtdb.firebaseio.com/membretadas.json'`.
- `INITIAL_DATA`: **351** registros con esquema de **12 campos**:
  `{ id, empresa, descripcion, tipo, mes, año, banco, parte, notas, ubicacion, foto, caja }`.
  - **Ubicaciones en `INITIAL_DATA`**: `Almacén` (**278**), `Derecha` (**30**), `Izquierda` (**26**), `Encima` (**17**).
  - **Cajas en `Almacén`**: **30** valores distintos (`C1`, `C2`, `C4`–`C31`; no existe `C3`, 0 registros sin caja).
  - **Empresas (`24` valores únicos)**: `COMPANY_COLORS` mapea **17** (`Avante`, `Ssoma`, `Alcaba`, `Amasc`, `MJC`, `Freddy Estrada`, `Global`, `Evaneabel`, `Diana`, `JamDermo`, `Johana Dreyfus`, `Henriod`, `Olmos`, `Maria Torres`, `Milly`, `Sea Lilly`, `Importaciones`); las **7** restantes en `INITIAL_DATA` (`Bingo Office`, `Diana & G.A`, `Global Solutions in Human Management S.A.C.`, `JAM Dermo Transporte`, `Johanna Dreyfus`, `Mauricio`, `Tangram`) caen al color `var(--gold)` vía `getCompanyColor()`.
  - **Tipos documentales**: `standardTipos` y `#formTipo` definen **6** opciones (`Compras y Bancos`, `Ventas`, `Importaciones`, `Validación`, `Impuestos`, `Documentos Varios`). `TIPO_COLORS` añade `'CyB'`. En `INITIAL_DATA` existen **11** registros con valores fuera de esa lista (`Compras` [1], `Documentos` [6], `Varios` [4]) que muestran badge por defecto y quedan excluidos si hay al menos un checkbox de tipo marcado (`filters.tipos.size > 0`).
  - **Campo `foto`**: presente en `INITIAL_DATA` (rutas de referencia), inicializado en `''` al crear y preservado con `...inventoryData[index]` al editar, pero sin input en `#archivadorForm`, sin renderizado en UI y ausente de `exportToCSV` (que exporta 11 columnas).
- `INITIAL_MEMBRETADA_DATA`: **6** bloques oficiales provenientes de `MEMBRETADA/1.zip`–`6.zip` (**1,100** folios totales, todos inicialmente en `'Estante Izquierdo'`, estado `'Disponible'`):
  `{ id, zipNumero, zipArchivo, empresa, razonSocial, ruc, libro, numeroLibro, cantidadHojas, hojasDisponibles, folioInicio, folioFin, tipoFolios, notaria, fechaLegalizacion, anioLibro, registroNotarial, ubicacion, estado, paquetes, notas }`.
  - **Paquetes divididos (`paquetes`)**: ZIP #6 (`300` hojas) usa `paquetes: 2` para generar **2 carátulas PDF** separadas (Paquete `1/2`: folios `001–150`; Paquete `2/2`: folios `151–300`).
  - Empresas: `'Global Solutions in Human Management S.A.C.'` (ZIP #1, #4, #5) y `'Johana Dreyfus'` (ZIP #2, #3, #6). Notarías: `'Manuel Gálvez Succar'` y `'Dr. Manuel Noya de la Piedra'`.
  - `LIBRO_MEM_COLORS`: mapea 6 libros contables estándar para los indicadores cromáticos del filtro lateral.

### 4.2 Estado Global en Memoria
- `activeModule`: `'archivadores' | 'membretadas'`.
- Archivadores: `inventoryData`, `currentFilteredData`, `currentView` (`'table' | 'cards' | 'boxes'`), `currentSort` (`{ column: 'id', direction: 'asc' }`), `selectedIds` (`Set`), `bulkMoveTargetIds`, `deleteTargetId`, `currentLabelBoxKey`, `isSyncingToCloud`, `pendingCloudSync`, `filters`.
- Hojas Legalizadas: `membretadaData`, `currentFilteredMembretadas`, `currentMemView` (`'cards' | 'table'`), `currentMemSort` (`{ column: 'zipNumero', direction: 'asc' }`), `isSyncingMembretadasToCloud`, `pendingMembretadasCloudSync`, `memFilters` (`search`, `ubicacion`, `notaria`, `anio`, `estado`, `empresas` `Set`, `libros` `Set`).

### 4.3 Arquitectura Funcional por Módulos
- **Arranque, Módulos, Tema y Persistencia**: `DOMContentLoaded` -> `init()` -> `initTheme()`, `loadData()`, `loadMembretadasData()`, puebla filtros/datalists de ambos módulos, aplica filtros, consulta `fetchFromFirebase(true)` + `fetchMembretadasFromFirebase(true)` y registra `focus` + `setInterval(..., 15000)` (omitido si `document.hidden`). `switchModule()` alterna cabecera, barra lateral, vistas y contadores.
  - `syncToFirebase()` / `syncMembretadasToFirebase()`: envían `PUT` serializado con `isSyncing*` / `pending*`.
  - `fetchFromFirebase(silent)` / `fetchMembretadasFromFirebase(silent)`: `GET`; en membretadas, si el nodo remoto está vacío o `null`, siembra el arreglo local en `/membretadas.json`.
- **Archivadores (Filtros, Vistas, Traslados, CRUD y Etiquetas)**:
  - `populateFilterOptions()`, `populateEmpresasDatalist()` (fusiona empresas de ambos módulos), `populateCajasDatalists()`, `getCajasList()`, `applyFilters()`, `handleSort()`, `switchView()`, `renderData()`, `renderStats()`, `renderFilterChips()`, `renderTable()`, `renderCards()`, `renderBoxes()`, `formatUbicacionBadge()`.
  - Selección/traslados: `toggleItemSelection()`, `toggleSelectAllVisible()`, `clearSelection()`, `updateSelectionUI()`, `filterBySpecificBox()`, `assignSelectedToBox()`, `promptCreateNewBox()`, `promptMoveAllBoxItems()`, `openBulkMoveModal()`, `confirmExecuteBulkMove()`, `applyFloatBulkMove()`.
  - CRUD/Reset/CSV/Etiquetas: `openAddModal()`, `openEditModal()`, `handleFormSubmit()`, `confirmDelete()`, `executeDelete()`, `promptResetInitialData()`, `confirmResetInitialData()`, `exportToCSV()`, `openBoxLabelModal()`, `generateSingleLabelHTML()`, `executePrintBoxLabel()`.
- **Hojas Legalizadas (Filtros, Vistas, CRUD, CSV y Carátulas PDF)**:
  - `populateMembretadaFilterOptions()`, `applyMembretadaFilters()`, `handleMemSort()`, `sortMembretadas()`, `switchMemView()`, `renderMembretadasData()`, `renderMembretadasCards()`, `renderMembretadasTable()`, `renderMembretadaChips()`, `renderMembretadaStats()`, `updateModuleHeaderCounters()`.
  - CRUD/CSV: `openMembretadaAddModal()`, `openMembretadaEditModal()`, `onMemCantidadChange()`, `handleMembretadaFormSubmit()`, `confirmMembretadaDelete()`, `executeMembretadaDelete()`, `exportMembretadasToCSV()` (20 columnas UTF-8 BOM, incluye `Paquetes`).
  - Carátulas PDF: `expandMembretadaPackets()`, `openCaratulaModal()`, `closeCaratulaModal()`, `populateCaratulaSelect()`, `getCaratulaConfig()`, `getCaratulaTargetPackets()`, `updateCaratulaPreview()`, `generateSingleCaratulaHTML()`, `executePrintCaratula()`.
- **Utilidades**: `getCompanyColor()`, `hexToRgba()`, `showToast()` (escapa `message`), `toggleMobileSidebar()`, `highlightText()`, `escapeHtml()`, `escapeRegExp()`, listener `keydown` (`Escape` cierra todos los modales).

### 4.4 Deuda Técnica y Comportamientos Conocidos (Estado Actual del Código)
- **Respaldo JSON muerto**: `exportBackupJSON()`, `triggerImportJSON()` y `handleImportJSON()` están definidos en `<script>` pero sin botones ni `<input id="importJsonFileInput">` en HTML, y `handleImportJSON` invoca funciones inexistentes (`updateStats()`, `applyFiltersAndRender()`, `renderBoxesGrid()`).
- **Escape XSS residual en Archivadores**: `showToast` ya escapa `message`; persisten interpolaciones sin escapar en `renderTable` (`item.tipo`), `renderCards` (`item.tipo`, `item.mes`, `item.año`, `item.parte`), `addChip` (`text`), `promptMoveAllBoxItems` (`currentBoxName || 'Sin Caja'`) y `populateFilterOptions` (`tipo`, `emp`). El módulo de Hojas Legalizadas escapa todos sus campos con `escapeHtml()` o `textContent`.
- **Cierre por backdrop**: `#deleteConfirmModal` y `#resetConfirmModal` carecen de cierre por clic en backdrop (sí cierran con botón y `Escape`).
- **Formato físico de impresión de cajas**: `.sheet-a4`, `.sheet-a5` y `.sheet-compact` de etiquetas de caja solo modifican `padding` y `min-height` con `@page { margin: 8mm; size: auto; }` (las carátulas sí definen `@page size` en su ventana emergente).
- **Dependencias de red**: Google Fonts (`fonts.googleapis.com`, `fonts.gstatic.com`) y Firebase RTDB (`/archivadores.json`, `/membretadas.json`); conserva caché local en `localStorage`.
- **Asimetría `localStorage` V1/V3**: `saveData()` escribe `ARCHIVADORES_INVENTORY_DATA_V3` y `ARCHIVADORES_INVENTORY_DATA_V1`, mientras `fetchFromFirebase()` actualiza solo `V3`.
