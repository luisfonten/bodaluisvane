# 💍 Planificador de Bodas: Luis y Vane (Mobile-First Web App)

Aplicación Web Progresiva diseñada con enfoque **Mobile-First** para la gestión integral de la boda de Luis & Vane: presupuestos multi-escenario con Costo Binance y BCV, directorio de proveedores, cotizaciones, logística y control de invitados con mesas y dietas.

---

## 👥 MÓDULO DE INVITADOS: FILTRADO AVANZADO Y PARIDAD DE DATOS

El módulo de Invitados cuenta con una arquitectura de visualización desacoplada que permite aplicar múltiples filtros simultáneos garantizando **cero pérdida de datos** y **paridad total con la nube (Google Sheets)**:

### 1. Separación de Estado Maestro vs. Capa de Visualización
- **Arreglo Maestro (`appData.invitados`):** Mantiene en todo momento el 100% de los invitados registrados, sincronizado en tiempo real con `localStorage` y Google Sheets.
- **Función Pura `obtenerInvitadosFiltrados()`:** Calcula dinámicamente el subconjunto de invitados a renderizar en pantalla sin mutar jamás el arreglo maestro.

### 2. Edición en Línea 100% Segura por ID Único
- Cualquier cambio realizado directamente en la tabla (Nombre, Teléfono, Rol, Estado, Acompañantes, Restricciones, Mesa o Notas) busca al invitado por su **`ID_Invitado` único** (`INV-XXXX`).
- **Garantía Crítica:** Las ediciones nunca dependen del índice visible de la fila. Aunque existan filtros activos que oculten a otros invitados, jamás se sobreescribirá un registro equivocado ni se borrarán de la nube los invitados ocultos.

### 3. Botón Global "Ocultar Declinados"
- Ubicado en la barra superior de controles del módulo de invitados (`btnToggleOcultarDeclinados`).
- **Estado Inactivo:** Muestra `Ocultar Declinados` en tono neutro.
- **Estado Activo:** Se resalta en color rosa/fucsia acento y muestra el conteo exacto de personas excluidas: `Declinados ocultos (X)`.
- **Alcance Universal:** Excluye inmediatamente a todos los invitados con estado `"Declinado"` en:
  - La vista de tabla regular.
  - La vista filtrada por mesas.
  - La vista **`Agrupar por Mesas`**, recalculando automáticamente los contadores de cada mesa sin asistentes declinados.
  - En combinación con cualquier filtro de columna.
- **Interacción Inteligente:** Si el botón global está encendido y el usuario abre el filtro de la columna `Estado` y marca explícitamente `"Declinado"`, el botón global se apaga automáticamente para respetar la intención del usuario sin contradicciones.

### 4. Filtro Múltiple por Columna (Estilo Excel)
- Todos los encabezados de columna (`Nombre Completo`, `Contacto`, `Rol / Cortejo`, `Estado`, `Acomp.`, `Restricciones`, `Mesa`, `Notas`) disponen de un indicador interactivo `▾`.
- Al tocar el encabezado, se abre el **Menú de Filtro Múltiple**:
  - **Buscador interno:** Permite filtrar rápidamente entre las opciones de la columna (con `font-size: 16px` para evitar zoom indeseado en iPhone/Safari).
  - **Acciones rápidas:** Botones `Seleccionar todo` y `Limpiar`.
  - **Checkboxes con valores únicos:** Extrae dinámicamente los valores presentes en la base maestra con su conteo de registros (ej. `Confirmado (14)`, `Pendiente (6)`). Los campos vacíos se identifican claramente como `(Vacío)`.
  - **Lógica combinatoria:** Aplica lógica **OR** dentro de la misma columna (ej. mostrar Confirmados y Pendientes) y lógica **AND** entre diferentes columnas.
- **UX Móvil Optimizada (Portal en `document.body`):**
  - **Móviles (`<= 768px`):** Se despliega como un *Bottom Sheet* ergonómico con checkboxes de 44px de altura mínima táctil.
  - **Escritorio (`> 768px`):** Se despliega con posicionamiento flotante adaptativo (`position: fixed`) debajo del encabezado sin desbordarse de pantalla.
  - **Cero recortes:** Al renderizarse en el `body`, nunca es cortado por el `overflow-x: auto` de la tabla.
- **Encabezados Activos:** Las columnas con filtros aplicados se iluminan con fondo rosa acento y el ícono cambia a `▼`.

### 5. Barra de Resumen de Filtros Activos
- Al activar cualquier filtro (buscador, selector de mesa, botón global de declinados o filtros de columna), aparece una franja superior:
  **`Mostrando X de Y invitados`** acompañada del botón **`✕ Limpiar todos los filtros`** para restablecer la vista con un solo toque.

### 6. Compatibilidad con Nube y Presupuesto
- **Recargar Nube:** Recarga el 100% de la base desde Google Sheets y reaplica en el acto los filtros visuales activos.
- **Sincronizar con Presupuesto:** Lee directamente del arreglo maestro y calcula los confirmados totales sin verse afectado por filtros visuales temporales.

---

## 📁 ESTRUCTURA DE DISTRIBUCIÓN
- **`PUBLICAR_WEB_SEGURO/`**: Archivos estáticos listos para subir a GitHub Pages (`index.html`, `app.js`, `style.css`, `Manual_de_Uso_Boda.pdf`).
- **`BACKEND_NO_SUBIR/`**: Script privado de Google Apps Script (`CODIGO_GOOGLE_SHEETS.txt`) y guía de configuración (`README_INSTRUCCIONES.md`).
