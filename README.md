# Avante Consultores — Registro & Custodia Documental

> **Sistema Dinámico de Control, Registro y Custodia Física de Archivadores Contables y Cajas de Almacén**

[![GitHub Pages](https://img.shields.io/badge/Web-GitHub%20Pages-2ea44f?style=for-the-badge&logo=github)](https://avanteconsultoressacs-source.github.io/inventario-archivadores/)
[![Status](https://img.shields.io/badge/Estado-Producci%C3%B3n-blue?style=for-the-badge)](#)
[![Licence](https://img.shields.io/badge/Firma-Avante%20Consultores-DFB15B?style=for-the-badge)](#)

---

## 🌐 Enlace a la Aplicación Web en Vivo
Accede al sistema directamente desde cualquier navegador, tablet o celular sin necesidad de instalar nada:

👉 **[https://avanteconsultoressacs-source.github.io/inventario-archivadores/](https://avanteconsultoressacs-source.github.io/inventario-archivadores/)**

---

## 📋 Descripción del Proyecto

Aplicación web interactiva para la gestión integral y localización en menos de 30 segundos de archivadores físicos de palanca (8 cm lomo ancho) y cajas de depósito de archivo muerto, categorizados por empresa, banco, año y tipo documental para el despacho contable **Avante Consultores** (Perú). El dataset inicial embebido (`INITIAL_DATA`) contiene **351 archivadores** (**278** en `Almacén` distribuidos en **30** cajas: `C1`, `C2`, `C4`–`C31`, sin `C3`; además de `30` en `Derecha`, `26` en `Izquierda` y `17` en `Encima`).

### Características Principales

* **📊 351 Archivadores en Dataset Inicial**: Base de datos embebida (`INITIAL_DATA`) con **24** denominaciones de empresa cliente: **17** con color asignado en `COMPANY_COLORS` (*Avante*, *Ssoma*, *Alcaba*, *Amasc*, *MJC*, *Freddy Estrada*, *Global*, *Evaneabel*, *Diana*, *JamDermo*, *Johana Dreyfus*, *Henriod*, *Olmos*, *Maria Torres*, *Milly*, *Sea Lilly*, *Importaciones*) y **7** con color de respaldo dorado (`var(--gold)`): *Bingo Office*, *Diana & G.A*, *Global Solutions in Human Management S.A.C.*, *JAM Dermo Transporte*, *Johanna Dreyfus*, *Mauricio* y *Tangram*.
* **🏷️ Generador y Diseñador de Etiquetas Imprimibles (PDF)**:
  * Opciones de diseño configurables en vista previa e impresión: **A4 Hoja Completa**, **A5 Media Hoja** y **Etiqueta 10x15 cm (4x6")** (variantes `.sheet-a4`, `.sheet-a5`, `.sheet-compact` que ajustan `padding` y `min-height`; el CSS `@page` usa `size: auto; margin: 8mm;`, delegando el tamaño físico de papel al diálogo de impresión del navegador).
  * Rótulo institucional con monograma de Avante Consultores, resumen de periodos, lista detallada de folios y recuadro de firma/sello de custodia.
  * Impresión individual por caja o en lote para todas las cajas (1 por hoja).
* **🔍 Búsqueda y Filtrado Instantáneo**:
  * Filtrado multidimensional por Ubicación (*Izquierda*, *Derecha*, *Encima*, *Almacén*), Tipo Documental (*Compras y Bancos*, *Ventas*, *Importaciones*, *Validación*, *Impuestos*, *Documentos Varios* — además de 11 registros en `INITIAL_DATA` con tipos heredados no seleccionables en el panel lateral: *Compras*, *Documentos* y *Varios*), Empresa, Banco y Año.
  * Traducción automática del alias técnico "CyB" a "Compras y Bancos".
* **🗃️ Vistas Triples Especializadas**:
  1. **Tabla Contable (Libro Mayor)**: Alta densidad de datos con ordenación por columnas y casillas de selección múltiple.
  2. **Lomos de Archivador**: Simulación visual del lomo físico con código cromático de empresa y ojal metálico de extracción.
  3. **Cajas de Almacén**: Distribución física por cajas de cartón corrugado kraft (*Caja C1, C2, etc.*) con conteo de volúmenes y desglose por empresa.
* **⚡ Traslado Masivo de Ubicación**: Reubicación física en lote para archivadores seleccionados o visibles hacia cualquier estante o caja de almacén.
* **🌓 Modo Claro y Oscuro**: Paleta basada en la identidad oficial de Avante Consultores (Modo Claro en Papel Actuario Marfil `#FAF8F5` y Oro `#B38622`; Modo Oscuro en Azul Noche Obsidiana `#090F1B` y Oro Cepillado `#DFB15B`).
* **📜 Módulo Separado de Hojas Legalizadas (Membretadas)**:
  * Selector de módulo dedicado en cabecera (`.module-selector-bar`) para alternar entre **Archivadores** (`351` volúmenes) y **Hojas Legalizadas** (`6` bloques iniciales de `MEMBRETADA/1.zip`–`6.zip`, **1,100 folios** totales en `Estante Izquierdo`).
  * Registra por bloque: **Empresa**, **Cantidad de hojas**, **Notaría**, **R.U.C.**, **Razón Social**, **Libro legalizado**, **N.º de libro**, **Rango de folios**, **Fecha y Registro cronológico notarial**, **Ubicación física**, **Estado** (`Disponible`, `En uso`, `Agotado`), **Hojas disponibles** y **N.º de ZIP**.
  * Vistas de **Fichas Notariales** (`.folio-block-card`) y **Tabla Contable** ordenable, con filtros laterales propios (buscador libre, ubicación, notaría, libro contable, empresa, año y estado).
  * **Generador de Carátulas PDF para Sobres** (`caratulaModal` + carpeta lista para imprimir [CARATULAS_PDF](./CARATULAS_PDF)): reemplaza los post-its físicos con diseño imprimible en formatos **Media Hoja A5 (148 × 210 mm)**, **Rótulo Compacto 10 × 15 cm (4 × 6")** y **Hoja Completa A4 (210 × 297 mm)**, incluyendo el número de **ZIP** discreto en la esquina superior derecha, cuadro de control de folios usados, firma de custodia y división automática en paquetes (`paquetes: 2` en `ZIP #6`, generando **2 carátulas PDF**: `001–150` y `151–300`).
* **📥 Exportación a CSV**: Padrón descargable contextual por módulo con codificación UTF-8 con BOM (`\uFEFF`) para visualización en Microsoft Excel sin problemas de tildes ni la letra "ñ" (11 columnas en Archivadores —sin `foto`— y 20 columnas en Hojas Legalizadas).
* **💾 Persistencia Dual (Local + Nube)**: Almacena caché y cambios en `localStorage` (`ARCHIVADORES_INVENTORY_DATA_V3` + espejo `ARCHIVADORES_INVENTORY_DATA_V1`, y `ARCHIVADORES_MEMBRETADA_DATA_V1`) y sincroniza en vivo mediante HTTPS (`GET`/`PUT`) con Firebase Realtime Database (`FIREBASE_DB_URL` `/archivadores.json` y `FIREBASE_MEMBRETADAS_URL` `/membretadas.json`), además de cargar tipografías desde Google Fonts. Incluye restablecimiento al dataset inicial por módulo.

---

## 🚀 Despliegue en Google Sites

Para incrustar esta herramienta en una intranet o portal de Google Sites:
1. Abre tu sitio en Google Sites y selecciona **Insertar > Incorporar**.
2. En la pestaña **Mediante URL**, pega el enlace oficial:  
   `https://avanteconsultoressacs-source.github.io/inventario-archivadores/`
3. Ajusta el tamaño del bloque para visualización completa.

---

*Desarrollado para Avante Consultores — Control de Archivo Físico & Custodia Documental.*

---

## System Overview

Single-file client-side web application (`index.html`, mirrored byte-for-byte in `inventario_archivadores.html`) implementing two separated custody modules under a dedicated module selector: (1) **Archivadores** (physical archive tracking, search/filtering, bulk shelf/box transfers, CSV export, and printable box label generation; note JSON backup functions `exportBackupJSON`, `triggerImportJSON`, and `handleImportJSON` remain unwired/broken dead code) and (2) **Hojas Legalizadas / Membretadas** (notarized loose-sheet block registry seeded from `MEMBRETADA/1.zip`–`6.zip`, dual Cards/Table views, dedicated sidebar filters, CSV export, and printable envelope cover sheets / carátulas with corner ZIP numbers). State is cached locally in browser `localStorage` and synchronized over HTTPS with Firebase Realtime Database endpoints (`FIREBASE_DB_URL` `/archivadores.json` and `FIREBASE_MEMBRETADAS_URL` `/membretadas.json`). External fonts are loaded from Google Fonts.

## Local Interface & Invariants

All runtime code, styles, markup, and seed data live directly in the root files [index.html](./index.html) and its identical mirror [inventario_archivadores.html](./inventario_archivadores.html).

### Interface

- **Storage, Cloud & Dataset Constants**:
  - `[index.html:STORAGE_KEY]` — `localStorage` key `'ARCHIVADORES_INVENTORY_DATA_V3'` (`saveData()` also mirrors writes to `'ARCHIVADORES_INVENTORY_DATA_V1'`, whereas `fetchFromFirebase()` writes only `STORAGE_KEY`).
  - `[index.html:STORAGE_MEMBRETADAS_KEY]` — `localStorage` key `'ARCHIVADORES_MEMBRETADA_DATA_V1'` for notarized loose-sheet blocks.
  - `[index.html:THEME_KEY]` — `localStorage` key `'ARCHIVADORES_THEME'`.
  - `[index.html:FIREBASE_DB_URL]` — Firebase Realtime Database endpoint `'https://inventario-abd41-default-rtdb.firebaseio.com/archivadores.json'`.
  - `[index.html:FIREBASE_MEMBRETADAS_URL]` — Firebase Realtime Database endpoint `'https://inventario-abd41-default-rtdb.firebaseio.com/membretadas.json'`.
  - `[index.html:INITIAL_DATA]` — Embedded fallback array of 351 records using a 12-field schema (`id`, `empresa`, `descripcion`, `tipo`, `mes`, `año`, `banco`, `parte`, `notas`, `ubicacion`, `foto`, `caja`), with 278 items in `'Almacén'` across 30 distinct `caja` values (`C1`, `C2`, `C4`–`C31`; no `C3`). `foto` is initialized to `''` on new records and preserved on edit, but has no UI input, display element, or CSV export column.
  - `[index.html:INITIAL_MEMBRETADA_DATA]` — Embedded fallback array of 6 notarized sheet blocks (`1.zip`–`6.zip`, 1,100 sheets total in `'Estante Izquierdo'`) using schema (`id`, `zipNumero`, `zipArchivo`, `empresa`, `razonSocial`, `ruc`, `libro`, `numeroLibro`, `cantidadHojas`, `hojasDisponibles`, `folioInicio`, `folioFin`, `tipoFolios`, `notaria`, `fechaLegalizacion`, `anioLibro`, `registroNotarial`, `ubicacion`, `estado`, `paquetes`, `notas`). Block `6` sets `paquetes: 2` to split its 300 sheets across two envelopes/PDFs (`001–150` and `151–300`).
  - `[index.html:COMPANY_COLORS]`, `[index.html:TIPO_COLORS]`, `[index.html:UBICACION_COLORS]`, `[index.html:LIBRO_MEM_COLORS]` — Visual mapping tables: 17 mapped companies in `COMPANY_COLORS`, 7 document type entries in `TIPO_COLORS`, 5 location keys in `UBICACION_COLORS`, and 6 ledger book colors in `LIBRO_MEM_COLORS`.
- **Global Mutable State**:
  - `[index.html:activeModule]` (`'archivadores' | 'membretadas'`), `[index.html:inventoryData]`, `[index.html:currentFilteredData]`, `[index.html:currentView]` (`'table' | 'cards' | 'boxes'`), `[index.html:currentSort]` (`{ column: 'id', direction: 'asc' }`), `[index.html:selectedIds]` (`Set`), `[index.html:bulkMoveTargetIds]`, `[index.html:deleteTargetId]`, `[index.html:currentLabelBoxKey]`, `[index.html:isSyncingToCloud]`, `[index.html:pendingCloudSync]`, and `[index.html:filters]`.
  - Membretadas state: `[index.html:membretadaData]`, `[index.html:currentFilteredMembretadas]`, `[index.html:currentMemView]` (`'cards' | 'table'`), `[index.html:currentMemSort]` (`{ column: 'zipNumero', direction: 'asc' }`), `[index.html:isSyncingMembretadasToCloud]`, `[index.html:pendingMembretadasCloudSync]`, and `[index.html:memFilters]`.
- **Bootstrap, Module Switching, Theme & Persistence**:
  - `[index.html:init]`, `[index.html:DOMContentLoaded]`, `[index.html:switchModule]`, `[index.html:updateModuleHeaderCounters]`, `[index.html:initTheme]`, `[index.html:toggleTheme]`, `[index.html:setTheme]`
  - `[index.html:loadData]`, `[index.html:saveData]`, `[index.html:syncToFirebase]`, `[index.html:fetchFromFirebase]`, `[index.html:loadMembretadasData]`, `[index.html:saveMembretadasData]`, `[index.html:syncMembretadasToFirebase]`, `[index.html:fetchMembretadasFromFirebase]`
- **Filtering, Sorting & Views**:
  - Archivadores: `[index.html:populateFilterOptions]`, `[index.html:populateEmpresasDatalist]`, `[index.html:populateCajasDatalists]`, `[index.html:getCajasList]`, `[index.html:applyFilters]`, `[index.html:handleSort]`, `[index.html:switchView]`, `[index.html:renderData]`, `[index.html:renderStats]`, `[index.html:renderFilterChips]`, `[index.html:renderTable]`, `[index.html:renderCards]`, `[index.html:renderBoxes]`, `[index.html:formatUbicacionBadge]`.
  - Hojas Legalizadas: `[index.html:populateMembretadaFilterOptions]`, `[index.html:handleMemSearchInput]`, `[index.html:clearMemSearch]`, `[index.html:handleMemEmpresaCheckboxChange]`, `[index.html:handleMemLibroCheckboxChange]`, `[index.html:toggleAllMemEmpresas]`, `[index.html:toggleAllMemLibros]`, `[index.html:resetMembretadaFilters]`, `[index.html:applyMembretadaFilters]`, `[index.html:handleMemSort]`, `[index.html:sortMembretadas]`, `[index.html:updateMemSortIndicators]`, `[index.html:switchMemView]`, `[index.html:expandMembretadaPackets]`, `[index.html:renderMembretadasData]`, `[index.html:renderMembretadasCards]`, `[index.html:renderMembretadasTable]`, `[index.html:renderMembretadaChips]`, `[index.html:renderMembretadaStats]`, `[index.html:getEstadoBadgeClass]`.
- **Selection, Box Operations & Bulk Move**:
  - `[index.html:toggleItemSelection]`, `[index.html:toggleSelectAllVisible]`, `[index.html:clearSelection]`, `[index.html:updateSelectionUI]`
  - `[index.html:filterBySpecificBox]`, `[index.html:assignSelectedToBox]`, `[index.html:promptCreateNewBox]`, `[index.html:promptMoveAllBoxItems]`
  - `[index.html:openBulkMoveModal]`, `[index.html:closeBulkMoveModal]`, `[index.html:handleBulkBackdropClick]`, `[index.html:handleBulkModalUbicacionChange]`, `[index.html:confirmExecuteBulkMove]`, `[index.html:handleFloatUbicacionChange]`, `[index.html:applyFloatBulkMove]`
- **CRUD, Reset, Export & PDF Generators**:
  - Archivadores: `[index.html:openAddModal]`, `[index.html:openEditModal]`, `[index.html:closeModal]`, `[index.html:handleBackdropClick]`, `[index.html:handleFormSubmit]`, `[index.html:confirmDelete]`, `[index.html:closeDeleteModal]`, `[index.html:executeDelete]`, `[index.html:promptResetInitialData]`, `[index.html:closeResetModal]`, `[index.html:confirmResetInitialData]`, `[index.html:exportToCSV]` (active); `[index.html:exportBackupJSON]`, `[index.html:triggerImportJSON]`, `[index.html:handleImportJSON]` (unwired dead code).
  - Hojas Legalizadas: `[index.html:openMembretadaAddModal]`, `[index.html:openMembretadaEditModal]`, `[index.html:closeMembretadaModal]`, `[index.html:handleMemModalBackdropClick]`, `[index.html:onMemCantidadChange]`, `[index.html:handleMembretadaFormSubmit]`, `[index.html:confirmMembretadaDelete]`, `[index.html:executeMembretadaDelete]`, `[index.html:exportMembretadasToCSV]`.
  - Box Labels PDF: `[index.html:openBoxLabelModal]`, `[index.html:closeBoxLabelModal]`, `[index.html:handleLabelBackdropClick]`, `[index.html:populateLabelBoxesSelect]`, `[index.html:onLabelConfigChange]`, `[index.html:getLabelConfig]`, `[index.html:updateBoxLabelPreview]`, `[index.html:generateSingleLabelHTML]`, `[index.html:executePrintBoxLabel]`.
  - Carátulas PDF: `[index.html:openCaratulaModal]`, `[index.html:closeCaratulaModal]`, `[index.html:handleCaratulaBackdropClick]`, `[index.html:populateCaratulaSelect]`, `[index.html:getCaratulaConfig]`, `[index.html:getCaratulaTargetPackets]`, `[index.html:onCaratulaConfigChange]`, `[index.html:updateCaratulaPreview]`, `[index.html:generateSingleCaratulaHTML]`, `[index.html:executePrintCaratula]`.
- **UI & Utility Helpers**:
  - `[index.html:getCompanyColor]`, `[index.html:hexToRgba]`, `[index.html:showToast]`, `[index.html:toggleMobileSidebar]`, `[index.html:highlightText]`, `[index.html:escapeHtml]`, `[index.html:escapeRegExp]`, `[index.html:keydown]`

### Invariants

- `[index.html:loadData]`, `[index.html:fetchFromFirebase]`, `[index.html:loadMembretadasData]` & `[index.html:fetchMembretadasFromFirebase]`: `inventoryData` and `membretadaData` are replaced from `localStorage` or Firebase only when parsed JSON is a non-empty `Array`; missing local data falls back to `INITIAL_DATA` (`351` records) or `INITIAL_MEMBRETADA_DATA` (`6` records). In `fetchMembretadasFromFirebase()`, if remote `/membretadas.json` is `null` or empty, the local dataset is seeded via `PUT`.
- `[index.html:syncToFirebase]` & `[index.html:syncMembretadasToFirebase]`: Cloud writes are serialized via `isSyncingToCloud`/`pendingCloudSync` and `isSyncingMembretadasToCloud`/`pendingMembretadasCloudSync`.
- `[index.html:init]`: Periodic background polling (`15000ms` `setInterval`) skips both Firebase fetches while `document.hidden` is `true`.
- `[index.html:applyFilters]` & `[index.html:openEditModal]` & `[index.html:handleFormSubmit]`: Legacy `tipo === 'CyB'` is normalized/matched under `'Compras y Bancos'`; `filters.caja` is evaluated only when `filters.ubicacion === 'Almacén'`; `'__SIN_CAJA__'` and `'__SIN_BANCO__'` act as sentinel filters for blank fields. Only the 6 `standardTipos` appear in `#tipoCheckboxList` and `#formTipo`.
- `[index.html:handleFormSubmit]`, `[index.html:confirmExecuteBulkMove]`, `[index.html:applyFloatBulkMove]`: Assigning any location other than `'Almacén'` clears `item.caja` to `''`.
- `[index.html:renderBoxes]` & `[index.html:populateLabelBoxesSelect]` & `[index.html:generateSingleLabelHTML]`: Box grouping and label generation strictly filter `inventoryData` for `ubicacion === 'Almacén'`, sort named boxes numerically, and group blank `caja` values under `'__SIN_CAJA__'`.
- `[index.html:generateSingleCaratulaHTML]` & `[index.html:executePrintCaratula]`: Uses `expandMembretadaPackets()` and `getCaratulaTargetPackets()` so blocks with `paquetes > 1` (such as `ZIP #6`, `paquetes: 2`) emit one cover sheet per packet with split folio ranges (`001–150` and `151–300`). Renders printable envelope cover sheets (`a5`, `postit` 10×15 cm, `a4`) with a corner `ZIP #N` stamp, company/RUC header, sheet count/range, notary details, and explicit `@page` size rules in the print popup.
- `[index.html:exportToCSV]` & `[index.html:exportMembretadasToCSV]`: Exports the active module (`currentFilteredData` across 11 columns for Archivadores, or `currentFilteredMembretadas` across 20 columns for Hojas Legalizadas) with UTF-8 BOM (`\uFEFF`) and CRLF endings. (`exportBackupJSON`, `triggerImportJSON`, and `handleImportJSON` remain unwired dead code in `<script>`.)
- `[index.html:keydown]` & modals: Pressing `Escape` closes all active modals (`closeModal`, `closeBulkMoveModal`, `closeDeleteModal`, `closeResetModal`, `closeBoxLabelModal`, `closeMembretadaModal`, `closeCaratulaModal`). `confirmResetInitialData()` restores either `INITIAL_DATA` or `INITIAL_MEMBRETADA_DATA` based on `activeModule`. `#deleteConfirmModal` and `#resetConfirmModal` have no backdrop-click handlers.

### Side Effects

- **Browser Storage (`localStorage`)**: `setTheme` writes `THEME_KEY`; `saveData` writes `JSON.stringify(inventoryData)` to both `STORAGE_KEY` (`ARCHIVADORES_INVENTORY_DATA_V3`) and `'ARCHIVADORES_INVENTORY_DATA_V1'`; `fetchFromFirebase` writes only `STORAGE_KEY`; `saveMembretadasData` and `fetchMembretadasFromFirebase` write `STORAGE_MEMBRETADAS_KEY` (`ARCHIVADORES_MEMBRETADA_DATA_V1`).
- **Network Requests**: Page load and print popups request Google Fonts (`fonts.googleapis.com`, `fonts.gstatic.com`); `fetchFromFirebase` and `fetchMembretadasFromFirebase` send `GET` to `/archivadores.json` and `/membretadas.json` on init, window `focus`, and every `15000ms` (when visible); `syncToFirebase` and `syncMembretadasToFirebase` send `PUT` on mutations (plus one-time seed `PUT` to `/membretadas.json` when remote is `null`/empty).
- **DOM, Timers & Dialogs**: Renderers rewrite `#tableBody`, `#cardsViewSection`, `#boxesGridContainer`, `#memCardsViewSection`, `#memTableBody`, `#chipsContainer`, `#memChipsContainer`, `#labelPreviewInner`, and `#caratulaPreviewInner`; `showToast` creates timed DOM elements (`3500ms` + `190ms`); `promptCreateNewBox` opens blocking `window.prompt()`.
- **File I/O & Printing**: `exportToCSV` / `exportMembretadasToCSV` create temporary `<a>` download links (`Blob` URL); `executePrintBoxLabel` and `executePrintCaratula` open `window.open()` print popups (falling back to `#printableLabelArea` + `window.print()`). (`exportBackupJSON` / `triggerImportJSON` are dead code not wired to any UI trigger.)

## Subdirectories & System Boundaries

This repository has a flat root layout with **0 code subdirectories**; all components reside in root files:

- **Application Entry (`index.html`)**: [./index.html](./index.html) — Self-contained HTML/CSS/JS application served by GitHub Pages.
- **Identical Mirror (`inventario_archivadores.html`)**: [./inventario_archivadores.html](./inventario_archivadores.html) — Byte-identical copy of `index.html` (kept in sync manually).
- **Product Spec (`PRODUCT.md`)**: [./PRODUCT.md](./PRODUCT.md) — Domain context, user personas, brand commitments, and accessibility targets.
- **Design System (`DESIGN.md`)**: [./DESIGN.md](./DESIGN.md) — Color tokens, typography (`Newsreader`, `Plus Jakarta Sans`), layout rules, and component guidelines.
- **Printable Envelope Covers (`CARATULAS_PDF/`)**: [./CARATULAS_PDF](./CARATULAS_PDF) — Ready-to-print A5 PDF cover sheets (7 individual PDFs — including 2 split packets for `ZIP #6` — plus 1 combined 7-page PDF).

## Global Invariants

- **Single-File Synchronization**: [./index.html](./index.html) and [./inventario_archivadores.html](./inventario_archivadores.html) share identical SHA-256 content; edits to application logic or styling should keep both files synchronized unless intentionally diverged.
- **Last-Write-Wins Cloud Sync**: Any mutation via `saveData()` overwrites `localStorage` and triggers a full-array `PUT` to `FIREBASE_DB_URL`, while `fetchFromFirebase()` replaces local `inventoryData` whenever the remote JSON array differs and is non-empty.
- **HTML XSS Escaping (Target Rule & Current Gaps)**: Dynamic user fields rendered into HTML should pass through `[index.html:escapeHtml]` (or `textContent`). Currently, all Hojas Legalizadas renderers/modals/carátulas, `showToast`, `renderBoxes`, `generateSingleLabelHTML`, `highlightText`, `formatUbicacionBadge`, and `confirmDelete` escape dynamic fields, whereas legacy Archivadores paths still interpolate unescaped values in `renderTable` (`${item.tipo}`), `renderCards` (`${item.tipo}`, `${item.mes}`, `${item.año}`, `${item.parte}`), `renderFilterChips`/`addChip` (`${text}`), `promptMoveAllBoxItems` (`${currentBoxName || 'Sin Caja'}`), and `populateFilterOptions` (`${tipo}`, `${emp}`).

## Global Side Effects

- **Firebase Realtime Database (`inventario-abd41-default-rtdb.firebaseio.com`)**: Shared remote JSON arrays at `/archivadores.json` and `/membretadas.json` read on startup/polling/focus and overwritten on local mutations.
- **Google Fonts (`fonts.googleapis.com` / `fonts.gstatic.com`)**: External stylesheet and font files fetched on initial load and print popup generation.
- **Browser `localStorage`**: Persists theme (`ARCHIVADORES_THEME`), archivadores JSON (`ARCHIVADORES_INVENTORY_DATA_V3` and write-mirror `ARCHIVADORES_INVENTORY_DATA_V1`), and hojas legalizadas JSON (`ARCHIVADORES_MEMBRETADA_DATA_V1`).
- **Browser Print / File Downloads**: Triggers `.csv` file downloads (`exportToCSV`, `exportMembretadasToCSV`) and popup/page print dialogs (`executePrintBoxLabel`, `executePrintCaratula`).

## System Verification

- Run: `<test-command>` (No package manifest, build step, or automated test suite is configured in this repository; verify manually by serving the static root over HTTP and exercising views, filters, CRUD, storage/Firebase sync, and print preview in a browser).
