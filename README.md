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

## 📋 MÓDULO DE LOGÍSTICA: GESTIÓN AVANZADA Y PARIDAD EN 3 CAPAS

El módulo de **Logística** mantiene paridad bidireccional estricta entre **Frontend (`localStorage`)**, **Google Apps Script (`CODIGO_GOOGLE_SHEETS.txt`)** y **Google Sheets (`Base_Datos_Boda`)**, incorporando sanitización XSS en el DOM y protección anti-inyección de fórmulas (`=`, `+`, `-`, `@`) antes de escribir en la hoja.

### 1. Ocultar Tareas Completadas y Deshacer Rápido
- **Vista por defecto:** Al abrir Logística solo se muestran las tareas activas (`Estado !== "Completada"`).
- **Interruptor rápido:** Botón **`Mostrar completadas (N)` / `Ocultar completadas (N)`** en la barra de controles. Al activar la vista de completadas, aparecen separadas en un bloque colapsable y visualmente atenuado (`✅ Completadas (N)`) al final de la pantalla.
- **Transición y Deshacer:** Al marcar una tarea como completada, aplica una transición de tachado + desvanecimiento (~350 ms), muestra un aviso discreto durante 5 segundos con el botón **`Deshacer`** y sincroniza de inmediato con Google Sheets.
- **KPIs y progreso real:** Tanto el Dashboard (**Avance Logístico**) como la cabecera de Logística (contadores + barra de progreso `completadas / total`) calculan siempre el total real sin verse alterados al ocultar completadas.

### 2. Gestión de Fecha Límite y Colaborador (`Fecha_Limite` y `Responsable`)
- **Colaborador (`Responsable`):** Campo editable en línea y en el modal con lista de sugerencias rápidas (`Luis`, `Vane`, `Ambos`, `Alma`, `William`, `Yulisa`, `Luis Soto`, `Proveedor`) que además permite escribir libremente cualquier otro nombre. Incluye filtro rápido por **Colaborador** (y opción *Sin colaborador*) en la barra superior.
- **Fecha Límite (`Fecha_Limite`):** Selector nativo `<input type="date">` que almacena en formato estándar `YYYY-MM-DD` (como texto seguro en Sheets para evitar desfases de zona horaria) y muestra formato corto `DD/MM` en pantalla.
- **Indicadores de urgencia (tareas activas):**
  - 🔴 **Rojo (`Vencida` / `Hoy`):** Fecha pasada o igual a hoy.
  - 🟠 **Ámbar (`Mañana`):** Fecha correspondiente al día siguiente.
  - 📅 **Neutro:** Fechas futuras o `Sin fecha`.
- **Diseño adaptable:** Tabla editable completa en escritorio (`> 768px`) y tarjetas táctiles con edición directa en móvil (`<= 768px`), compatibles con tema claro y oscuro.

### 3. Ordenamiento Interactivo Inteligente
- **Escritorio:** Encabezados clicables (`Tarea`, `Categoría`, `Colaborador`, `Fecha`, `Prioridad`, `Estado`) con indicadores `▲` / `▼`.
- **Móvil:** Selector compacto **"Ordenar por..."** + botón de dirección (`▲/▼`).
- **Reglas de ordenamiento:**
  - **Fecha:** Orden cronológico real; las tareas **sin fecha** permanecen siempre al final (ascendente y descendente).
  - **Prioridad:** Orden lógico (`Alta` → `Media` → `Baja`), no alfabético.
  - **Colaborador:** Orden alfabético; las tareas sin colaborador quedan al final.
  - **Tarea y Categoría:** Orden alfabético normalizado (ignorando mayúsculas y tildes).
  - **Estado:** `Pendiente` / `En Progreso` primero, `Completada` al final.
- **Persistencia de preferencias:** La columna ordenada, la dirección y el estado de `Ocultar completadas` se guardan en `localStorage` y se sincronizan en la pestaña `Configuracion` (`Logistica_Ocultar_Completadas`, `Logistica_Orden_Columna`, `Logistica_Orden_Direccion`).

### 4. Mapeo Exacto de las 8 Columnas de `Logistica` en Google Sheets
| Col | Cabecera Exacta | Descripción y Formato |
|---|---|---|
| 1 | `ID_Tarea` | Identificador único (`TAR-001`, `TAR-002`...) |
| 2 | `Titulo_Tarea` | Nombre o descripción corta de la tarea |
| 3 | `Categoria_Logistica` | Categoría del plan de boda |
| 4 | `Responsable` | Colaborador asignado (sugerencias o texto libre; puede estar vacío) |
| 5 | `Fecha_Limite` | Fecha límite en formato texto `YYYY-MM-DD` (o vacío `""`) |
| 6 | `Prioridad` | `Alta`, `Media` o `Baja` |
| 7 | `Estado` | `Pendiente`, `En Progreso` o `Completada` |
| 8 | `Notas` | Detalles adicionales, direcciones o enlaces |

> `setupDatabase()` verifica que la pestaña `Logistica` conserve estas 8 cabeceras exactas (agregando solo las que faltaran y preservando columnas opcionales existentes como `Ruta_Foto`), sin borrar ni sobrescribir nunca tareas registradas.

### 5. Pasos para Actualizar Google Apps Script (Versión 4.7)
1. Abre tu hoja de cálculo `Base_Datos_Boda` en Google Sheets → menú **Extensiones → Apps Script**.
2. Selecciona todo el código actual (`Ctrl + A`), bórralo y pega el contenido íntegro de `BACKEND_NO_SUBIR/CODIGO_GOOGLE_SHEETS.txt`.
3. Guarda el proyecto (`Ctrl + S`). Opcionalmente ejecuta la función `setupDatabase` una vez para verificar cabeceras y claves de configuración.
4. Haz clic en **Implementar → Gestionar implementaciones** (o **Nueva implementación** → tipo **Aplicación web** → Ejecutar como **Yo** → Quién tiene acceso: **Cualquiera**) y publica la nueva versión.
5. Si generaste una nueva implementación con URL distinta, actualiza el enlace `/exec` en la app dentro de **⚙️ Configurar Tasas y Meta**.

---

## 📁 ESTRUCTURA DE DISTRIBUCIÓN
- **`PUBLICAR_WEB_SEGURO/`**: Archivos estáticos listos para subir a GitHub Pages (`index.html`, `app.js`, `style.css`, `Manual_de_Uso_Boda.pdf`, `README.md`) — libre de scripts privados.
- **`BACKEND_NO_SUBIR/`**: Script privado de Google Apps Script (`CODIGO_GOOGLE_SHEETS.txt`) y guía de configuración (`README_INSTRUCCIONES.md`).
