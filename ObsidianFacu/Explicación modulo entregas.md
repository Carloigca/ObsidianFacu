# Flujos y Componentes del Módulo de Entregas (Modo Kiosco)

Este documento resume la arquitectura del **Módulo de Entrega de Pedidos** (exclusivo del rol **Sector Comedor**) y detalla en qué momento interviene cada vista, componente, *composable*, *helper* y servicio en **todos los posibles usos del sistema**.

---

## 1. Arquitectura General y Piezas del Módulo

```mermaid
flowchart TD
    KDV["KioskDeliveryView.vue (Vista coordinadora)"]

    KH["KioskHeader.vue (Cabecera, reloj, turnos y accesos)"]
    KSP["KioskSearchPanel.vue (Buscador en 3 pestañas)"]
    NK["NumericKeypad.vue (Teclado numérico táctil)"]
    PMC["PersonMealCard.vue (Tarjeta de persona y sus 4 comidas)"]
    DSM["DeliverySummaryModal.vue (Modal de resumen, responsable y confirmación)"]
    TDM["TurnDeliveriesModal.vue (Modal de entregas del turno)"]
    DaySM["DailySummaryModal.vue (Modal de totales del día)"]

    UIT["useInactivityTimer.js (Composable de inactividad 60s)"]
    KHelp["kioskHelpers.js (Fechas, horas y cálculo de turno)"]
    DelSrv["deliveries.js (Servicios HTTP hacia /api/*)"]

    KDV --> KH
    KDV --> KSP
    KSP --> NK
    KDV --> PMC
    KDV -->|"v-if mostrarConfirmacion"| DSM
    KDV -->|"v-if mostrarEntregasTurno"| TDM
    KDV -->|"v-if mostrarResumenDia"| DaySM

    KDV -.-> UIT
    KDV -.-> KHelp
    KDV -.-> DelSrv
    KSP -.-> DelSrv
    TDM -.-> DelSrv
    DaySM -.-> DelSrv
```

### Catálogo de archivos del módulo

| Pieza | Tipo | Cuándo está montado / activo | Responsabilidad principal |
| :--- | :--- | :--- | :--- |
| [KioskDeliveryView.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/views/entregas/KioskDeliveryView.vue) | Vista raíz (`/kiosco`) | Siempre mientras el operador está en el Kiosco | Estado central (`listaRetiro`, turno activo, modales, salud de la API, mantenimiento `503` y registro `POST /api/deliveries`). |
| [KioskHeader.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/KioskHeader.vue) | Componente fijo | Siempre (salvo pantalla bloqueante de `503`) | Muestra operador, reloj, selector de las 4 comidas, banner de sin conexión y botones: *Entregas del turno*, *Entregas totales del día* y *Cerrar sesión*. |
| [KioskSearchPanel.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/KioskSearchPanel.vue) | Componente fijo | Siempre (columna izquierda) | Gestiona las 3 pestañas de búsqueda (*Por DNI*, *Nombre o Apellido*, *Por Sector*) y expone `limpiarBuscador()` al padre. |
| [NumericKeypad.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/NumericKeypad.vue) | Subcomponente | Cuando la pestaña activa en `KioskSearchPanel` es `'dni'` (`v-if="modoBusqueda === 'dni'"`) | Teclado numérico en pantalla (`inputmode="none"` + `readonly`), valida 7–8 dígitos en vivo y emite `@buscar`. |
| [PersonMealCard.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/PersonMealCard.vue) | Componente repetido (`v-for`) | Cuando `listaRetiro.length > 0` (1 instancia por persona agregada) | Muestra datos de la persona, botón *Quitar* y sus 4 comidas con triple codificación (`✓ Autorizada pendiente`, `✓✓ Ya entregada`, `✕ No autorizada`). |
| [DeliverySummaryModal.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/DeliverySummaryModal.vue) | Modal condicional | Al tocar *Continuar a confirmar entrega* (`v-if="mostrarConfirmacion"`) | Muestra resumen de viandas, exige responsable (titular, integrante del grupo o tercero con Nombre + DNI) y emite `@confirmar`. |
| [TurnDeliveriesModal.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/TurnDeliveriesModal.vue) | Modal condicional | Al tocar *Entregas del turno* (`v-if="mostrarEntregasTurno"`) | Lista entregas realizadas hoy con filtro por comida/*Todas*, paginación del servidor y detalle expandible por entrega. |
| [DailySummaryModal.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/DailySummaryModal.vue) | Modal condicional | Al tocar *Entregas totales del día* (`v-if="mostrarResumenDia"`) | Muestra KPIs globales (Autorizadas, Entregadas, Pendientes) y desglose por comida y menú. |
| [useInactivityTimer.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/composables/useInactivityTimer.js) | Composable | Activo durante todo el ciclo de vida de `KioskDeliveryView` | Escucha `pointerdown`, `keydown` y `scroll`; a los 60 s sin actividad dispara el reinicio del Kiosco. |
| [kioskHelpers.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/utils/kioskHelpers.js) | Utilidades | Usado al iniciar, actualizar reloj y armar peticiones | Formatea fechas/horas y calcula automáticamente la comida en curso (`resolverComidaEnCurso`). |
| [deliveries.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/services/deliveries.js) | Capa de servicios | En cada llamada HTTP del módulo | Centraliza las funciones que llaman a Axios (`apiService`) para los 9 endpoints usados por el Kiosco. |

---

## 2. Matriz Rápida: Componentes por Caso de Uso

| Caso de uso / Flujo | `KioskDeliveryView` | `KioskHeader` | `KioskSearchPanel` | `NumericKeypad` | `PersonMealCard` | `DeliverySummaryModal` | `TurnDeliveriesModal` | `DailySummaryModal` | `useInactivityTimer` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1. Carga inicial, reloj y turno automático** | ✅ | ✅ | ✅ | ✅ *(pestaña inicial)* | — | — | — | — | ✅ |
| **2. Cambiar turno manualmente** | ✅ | ✅ | ✅ *(watch si hay sector)* | — | ✅ *(badge turno)* | — | — | — | — |
| **3A. Buscar persona por DNI** | ✅ | — | ✅ | ✅ | ✅ *(al agregarse)* | — | — | — | — |
| **3B. Buscar por Nombre/Apellido** | ✅ | — | ✅ | — | ✅ *(al agregarse)* | — | — | — | — |
| **3C. Buscar grupo por Sector** | ✅ | — | ✅ | — | ✅ *(1 por persona)* | — | — | — | — |
| **4. Seleccionar/desmarcar comidas** | ✅ | — | — | — | ✅ | — | — | — | — |
| **5. Confirmar y entregar viandas** | ✅ | — | ✅ *(se limpia al éxito)* | — | — | ✅ | — | — | ✅ *(no corta si envía)* |
| **6A. Cancelación / edición manual** | ✅ | — | ✅ *(limpiar inputs)* | ✅ *(Limpiar/Borrar)* | ✅ *(Quitar)* | ✅ *(Volver/✕)* | — | — | — |
| **6B. Cancelación por inactividad (60 s)** | ✅ | — | ✅ *(limpiarBuscador)* | ✅ *(vía v-model vacío)* | ❌ *(se desmonta)* | ❌ *(se desmonta)* | ❌ *(se desmonta)* | ❌ *(se desmonta)* | ✅ *(dispara)* |
| **7. Ver "Entregas del turno"** | ✅ | ✅ *(botón)* | — | — | — | — | ✅ | — | ✅ |
| **8. Ver "Entregas totales del día"** | ✅ | ✅ *(botón)* | — | — | — | — | — | ✅ | ✅ |
| **9. Errores: `409`, sin red y `503`** | ✅ | ✅ *(banner red)* | — | — | ✅ *(se actualiza en 409)* | ✅ *(alerta + Reintentar)* | ✅ *(alerta)* | ✅ *(Reintentar)* | — |
| **10. Cerrar sesión** | ✅ | ✅ *(botón)* | — | — | — | — | — | — | ✅ *(se limpia)* |

---

## 3. Detalle Paso a Paso de Todos los Flujos

### Flujo 1: Carga inicial del Modo Kiosco (Montaje, turno automático y monitores)
1. **Protección de ruta (`router/index.js`):** Verifica que el usuario esté logueado y tenga `rol === 'Sector Comedor'`.
2. **Montaje de [KioskDeliveryView.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/views/entregas/KioskDeliveryView.vue#L367-L375) (`onMounted`):**
   - Actualiza fecha y hora con `actualizarReloj()` ([kioskHelpers.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/utils/kioskHelpers.js#L17-L45)) e inicia un `setInterval` cada **15 s**.
   - Llama a `cargarHorariosIniciales()` → `GET /api/configuration`:
     - Si `data.mantenimiento` es `true`, muestra directamente la pantalla bloqueante de mantenimiento.
     - Si no, usa `resolverComidaEnCurso()` ([kioskHelpers.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/utils/kioskHelpers.js#L64-L105)) para determinar qué turno está activo según la hora actual (o usa horarios por defecto si falla).
   - Llama a `chequearSaludApi()` → `GET /api/health` e inicia un `setInterval` cada **30 s**, además de suscribirse a los eventos `online` y `offline` del navegador.
   - Activa [useInactivityTimer.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/composables/useInactivityTimer.js#L27-L32) con límite de **60.000 ms (60 s)**.
3. **Montaje de hijos iniciales:**
   - [KioskHeader.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/KioskHeader.vue): renderiza operador, reloj y el botón del turno activo resaltado.
   - [KioskSearchPanel.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/KioskSearchPanel.vue#L301-L303): en su propio `onMounted` llama a `cargarSectores()` (`GET /api/sectors?pag=1..N` recorriendo todas las páginas) para dejar lista la pestaña *Por Sector*, y muestra por defecto la pestaña *Por DNI* con [NumericKeypad.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/NumericKeypad.vue).

---

### Flujo 2: Cambio manual de comida / turno en curso
1. El operador toca otra comida (ej. *Merienda*) en la barra de navegación de [KioskHeader.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/KioskHeader.vue#L114-L120), que emite `@seleccionar-comida`.
2. [KioskDeliveryView.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/views/entregas/KioskDeliveryView.vue#L338-L340) actualiza `comidaActivaId`.
3. Efectos reactivos inmediatos:
   - En [PersonMealCard.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/PersonMealCard.vue#L50-L51) cambia qué comida muestra la etiqueta **"Turno actual"**.
   - En [KioskSearchPanel.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/KioskSearchPanel.vue#L292-L299), un `watch` detecta el cambio: si estaba abierta la pestaña *Por Sector* con un sector elegido, vuelve a consultar `GET /api/authorized-meals` para el nuevo turno.

---

### Flujo 3: Búsqueda e incorporación de personas al retiro (3 modalidades)

#### 3.A Búsqueda por DNI (Pestaña *Por DNI*)
1. El operador toca dígitos en [NumericKeypad.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/NumericKeypad.vue#L27-L62): valida `/^\d{7,8}$/` en tiempo real y habilita *"Buscar por DNI"*. Al tocarlo emite `@buscar`.
2. [KioskSearchPanel.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/KioskSearchPanel.vue#L66-L87) ejecuta `handleBuscarPorDni` → `GET /api/personnel?dni=<dni>&activo=true`.
3. Si existe, limpia el DNI y emite `@seleccionar-persona` hacia `KioskDeliveryView`. (Si no existe, muestra toast informativo).

#### 3.B Búsqueda alternativa por Nombre o Apellido (Pestaña *Nombre o Apellido*)
1. El operador escribe nombre y/o apellido en [KioskSearchPanel.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/KioskSearchPanel.vue#L92-L124) y envía el formulario.
2. Llama a `GET /api/personnel?activo=true&nombre=...&apellido=...` y lista las coincidencias.
3. Al tocar una persona de los resultados, emite `@seleccionar-persona` hacia `KioskDeliveryView`.

#### 3.C Búsqueda grupal por Sector (Pestaña *Por Sector*)
1. El operador filtra sectores (ignorando tildes/mayúsculas con `normalizarTexto`) y toca un sector en [KioskSearchPanel.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/KioskSearchPanel.vue#L158-L211).
2. `seleccionarSector` recorre las páginas de `GET /api/authorized-meals?sector=<id>&fecha=<hoy>&comida=<turno>&pag=1..N` quedándose **solo con las solicitudes en estado `'Autorizado'`** (pendientes de entrega).
3. El operador marca varias personas (o *"Seleccionar todas"*) y toca agregar al retiro → emite `@seleccionar-varias` hacia `KioskDeliveryView`.

---

### Flujo 4: Carga de comidas de la persona y selección en tarjeta
1. Cuando [KioskDeliveryView.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/views/entregas/KioskDeliveryView.vue#L179-L220) recibe `@seleccionar-persona` (o `@seleccionar-varias` iterando con `agregarVariasAlRetiro`):
   - Verifica que la persona no esté ya en `listaRetiro` (si ya está, muestra toast y evita duplicarla).
   - Llama a `GET /api/authorized-meals/{person_id}?fecha=<hoy>`.
   - **Preselección inteligente:** si la comida del turno actual está en estado `'Autorizado'`, agrega su `solicitud_id` automáticamente a `solicitudesSeleccionadas`.
2. Se monta una tarjeta [PersonMealCard.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/PersonMealCard.vue#L44-L93) por cada persona en `listaRetiro`, cruzando las 4 comidas del día con la respuesta de la API:
   - **`✓ Autorizada pendiente`:** botón habilitado; al tocarlo emite `@toggle-solicitud` y `KioskDeliveryView` (`toggleSolicitudPersona`) marca o desmarca esa vianda (permite retirar también otras comidas autorizadas del mismo día).
   - **`✓✓ Ya entregada`:** deshabilitado (no seleccionable).
   - **`✕ No autorizada`:** cualquier comida que no venga autorizada/entregada (sin pedido, confirmada o rechazada); deshabilitado.
3. Cuando `totalViandasSeleccionadas > 0`, se habilita el botón **"Continuar a confirmar entrega (N viandas)"**.

---

### Flujo 5: Resumen, designación de responsable y confirmación de entrega
1. Al tocar *"Continuar a confirmar entrega"*, `KioskDeliveryView` pone `mostrarConfirmacion = true` y se monta [DeliverySummaryModal.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/DeliverySummaryModal.vue).
2. **Reglas de responsable en `DeliverySummaryModal.vue`:**
   - **Caso A — Retiro individual (1 persona con viandas):** un `watch(..., { immediate: true })` ([DeliverySummaryModal.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/DeliverySummaryModal.vue#L68-L81)) preselecciona automáticamente a esa misma persona como titular responsable, dando opción a cambiar a *"Retira un tercero"*.
   - **Caso B — Retiro grupal (2+ personas con viandas):** obliga a elegir con un toque quién del grupo retira (`retiradorSeleccionadoId`), o cambiar a la pestaña *"Retira un tercero"*.
   - **Caso C — Retira un tercero:** habilita inputs de **Nombre y Apellido** (solo letras/espacios) y **DNI** (7–8 dígitos), validados reactivamente con `errorNombreTercero` y `errorDniTercero` ([DeliverySummaryModal.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/DeliverySummaryModal.vue#L84-L102)).
3. El botón *"✓ Confirmar entrega"* permanece deshabilitado hasta que `puedeConfirmar` sea `true` (y se bloquea mientras `enviando === true` para impedir doble envío).
4. Al confirmar, emite `@confirmar(payload)` hacia `handleConfirmarEntrega` ([KioskDeliveryView.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/views/entregas/KioskDeliveryView.vue#L117-L130)):
   - Envía `POST /api/deliveries` con `{ solicitudes, retirador_id | (nombre_retirador, dni_retirador) }`.
   - **Éxito (`201`):** cierra `DeliverySummaryModal`, vacía `listaRetiro`, ejecuta `searchPanelRef.value?.limpiarBuscador()` y muestra toast verde con la hora exacta devuelta por el servidor (`Entrega registrada con éxito a las HH:mm hs`). **Vuelve al inicio de inmediato.**

---

### Flujo 6: Cancelación de entrega (Manual vs. Automática por Inactividad)

#### 6.A Cancelación o edición manual por el operador
- **En el teclado numérico ([NumericKeypad.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/NumericKeypad.vue#L48-L56)):** botones *⌫ Borrar* (quita el último dígito) y *Limpiar* (vacía el DNI).
- **Quitar una persona del retiro ([PersonMealCard.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/PersonMealCard.vue#L111-L118)):** botón *Quitar* → emite `@quitar-persona` → `quitarPersonaDelRetiro` la elimina de `listaRetiro` (si era la única, vuelve al estado vacío inicial).
- **Salir del resumen sin confirmar ([DeliverySummaryModal.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/DeliverySummaryModal.vue#L158-L166)):** botones `✕` o *"Volver y editar"* → emiten `@cerrar` → `cerrarModalConfirmacion` desmonta el modal limpiando errores previos, pero **conserva `listaRetiro`** para que el operador pueda corregir la selección.

#### 6.B Cancelación / reinicio automático por tiempo (Inactividad de 60 s)
1. [useInactivityTimer.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/composables/useInactivityTimer.js#L13-L25) reinicia su `setTimeout` de `60000` ms con cada evento `pointerdown`, `keydown` o `scroll`.
2. Si pasan **60 segundos sin interacción**, ejecuta el callback registrado en [KioskDeliveryView.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/views/entregas/KioskDeliveryView.vue#L64-L79):
   - Primero verifica `if (!enviandoEntrega.value)` (si hay un `POST /api/deliveries` esperando respuesta del servidor, **no** corta la operación).
   - Ejecuta `resetearKiosco()` ([KioskDeliveryView.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/views/entregas/KioskDeliveryView.vue#L55-L63)):
     - Vacía `listaRetiro` (desmonta todos los `PersonMealCard`).
     - Pone en `false` `mostrarConfirmacion`, `mostrarEntregasTurno` y `mostrarResumenDia` (desmonta cualquier modal abierto).
     - Limpia estados de error.
     - Llama a `searchPanelRef.value?.limpiarBuscador()` (expuesto con `defineExpose` en [KioskSearchPanel.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/KioskSearchPanel.vue#L260-L271)), vaciando DNI, inputs de nombre/apellido y selecciones de sector.
   - Si había algo abierto o cargado (`habiaActividad`), muestra el toast informativo *"Operación reiniciada por inactividad."*.

---

### Flujo 7: Consultar "Entregas del turno"
1. El operador toca *"Entregas del turno"* en [KioskHeader.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/KioskHeader.vue#L88-L94) → emite `@abrir-entregas` → `KioskDeliveryView` pone `mostrarEntregasTurno = true`.
2. Se monta [TurnDeliveriesModal.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/TurnDeliveriesModal.vue#L135-L145):
   - En `onMounted`, consulta `GET /api/configuration` para saber el tamaño de página (`porPagina`, fallback `25`) y llama a `cargarEntregas()`.
   - `cargarEntregas()` llama a `GET /api/deliveries?fecha=<hoy>&pag=1&comida_id=<comidaActivaId>`.
3. Dentro del modal, el operador puede:
   - **Filtrar por comida o ver "Todas"** (`seleccionarFiltroComida`): reinicia `pagina = 1` y vuelve a pedir `GET /api/deliveries`.
   - **Paginar (*← Anterior* / *Siguiente →*):** cambia `pagina` y pide al servidor el bloque correspondiente (`OFFSET` / `LIMIT`).
   - **Expandir una entrega (`verDetalle`):** llama a `GET /api/deliveries/{delivery_id}` y muestra debajo el empleado de comedor que entregó, el `#solicitud_id` y la hora exacta (si se vuelve a tocar, se colapsa).
   - **Cerrar (`✕`):** emite `@cerrar` y `KioskDeliveryView` desmonta el modal.

---

### Flujo 8: Consultar "Entregas totales del día"
1. El operador toca *"Entregas totales del día"* en [KioskHeader.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/KioskHeader.vue#L96-L102) → emite `@abrir-resumen` → `KioskDeliveryView` pone `mostrarResumenDia = true`.
2. Se monta [DailySummaryModal.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/DailySummaryModal.vue#L59-L76):
   - En `onMounted`, llama a `GET /api/deliveries/summary?fecha=<hoy>`.
   - Con propiedades `computed` (`resumenPorComida` y `totalesDia`) calcula los 3 KPIs globales (**Autorizadas**, **Entregadas**, **Pendientes**) y agrupa el detalle por cada comida y tipo de menú (*General*, *Vegetariano*, *Celíaco*).
3. Si falla la carga, habilita un botón **"Reintentar"** en el pie del modal; al tocar *"Volver al Kiosco"* o `✕`, emite `@cerrar` y se desmonta.

---

### Flujo 9: Manejo de conflictos (`409`), pérdida de red y mantenimiento (`503`)
- **Conflicto `409` al registrar entrega** ([KioskDeliveryView.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/views/entregas/KioskDeliveryView.vue#L133-L140)): si otra tablet entregó esa vianda recién, muestra qué persona y comida generaron conflicto tanto en un toast de advertencia como en la alerta dentro de `DeliverySummaryModal`, y llama a `recargarComidasListaRetiro()` para volver a pedir `GET /api/authorized-meals/{person_id}` de cada persona, pasando esa comida a `✓✓ Ya entregada` y quitándola de la selección.
- **Error de red o `500` al entregar** ([DeliverySummaryModal.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/DeliverySummaryModal.vue#L170-L181)): activa `permiteReintentarEntrega = true` y muestra un botón **"Reintentar"** dentro del mismo modal sin perder los datos cargados.
- **Caída de conexión detectada en segundo plano** ([KioskHeader.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/KioskHeader.vue#L53-L62)): cuando falla el `GET /api/health` periódico o salta el evento `offline`, `apiConectada` pasa a `false` y `KioskHeader` despliega arriba el banner rojo *"⚠ Sin conexión con el servidor"* con botón *"Reintentar conexión ahora"*. Cuando vuelve, muestra toast *"Conexión con el servidor restablecida"*.
- **Modo mantenimiento (`503`)** ([KioskDeliveryView.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/views/entregas/KioskDeliveryView.vue#L387-L393)): si `GET /api/configuration`, `GET /api/health`, la carga de comidas o el `POST /api/deliveries` devuelven `503`, activa `enMantenimiento = true`, ocultando todo el Kiosco y mostrando la pantalla bloqueante con el mensaje del administrador y el botón *"Verificar nuevamente"*.

---

### Flujo 10: Cierre de sesión
1. El operador toca *"Cerrar sesión"* en [KioskHeader.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/components/entregas/KioskHeader.vue#L104-L110) → emite `@cerrar-sesion`.
2. `handleCerrarSesion` en [KioskDeliveryView.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/views/entregas/KioskDeliveryView.vue#L346-L357) notifica `POST /api/auth/logout` y, en el `finally` (incluso si fallara la red), limpia Pinia (`authStore.removeAuth()`), borra el `token` de `localStorage`, muestra toast de éxito y redirige a `/login`.
3. Al desmontarse `KioskDeliveryView` (`onUnmounted`), limpia los intervalos del reloj y salud de la API, los listeners `online`/`offline` y el temporizador de inactividad.
