# Plan de Implementación Actualizado — Persona 4

Este plan refleja el estado real del repositorio tras los últimos cambios traídos con `git pull` y las nuevas reglas de negocio acordadas (sin bot de Telegram, sin control de mililitros ni remuestreo por volumen, con marcación manual de extracción por administrativo y CRON automático de inasistencias).

---

## 1. Resumen de lo que ya está implementado (post `git pull`)

Gran parte de las tareas base y de logística ya fueron desarrolladas e integradas al proyecto:

1. **Componente de mapa transversal (Fase 1 — 100% hecho):**
   - [Mapa.jsx](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/frontend/src/components/Mapa.jsx) (con `leaflet` y `react-leaflet`, soporte para `centros`, `centroSeleccionadoId`, `onSeleccionarCentro`, `transportista` y `recorrido` en `Polyline`) y su demostración en [Design.jsx](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/frontend/src/design/Design.jsx).
   - El flujo de turnos del paciente ya lo consume: [turnos.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/web/controllers/turnos.py) (`GET /api/centros`, `GET /api/centros/<centro_id>/turnos-libres`, reserva, cancelación y PDFs) junto a las pantallas de paciente (`Turno.jsx`, `SacarTurno.jsx`, `MiTurno.jsx`).

2. **Logística y Módulo 9 (Fase 3 — ~85% hecho):**
   - Adaptador del Módulo 9 de recorridos bajo `backend/src/adapters/recorridos/` ([`__init__.py`](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/adapters/recorridos/__init__.py) usando `crear_adaptador`, `interfaz.py`, `mock.py` y `real.py`).
   - Servicio de logística en [logistica/service.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/core/logistica/service.py): `es_dia_habil`, `generar_ordenes_del_dia`, `obtener_orden_del_dia_actual`, `marcar_parada_recogida`, `registrar_llegada_laboratorio_central` y `obtener_ubicacion_muestra` (con GPS simulado entre la última parada recogida y la siguiente pendiente).
   - Controlador [controllers/logistica.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/web/controllers/logistica.py) y vistas en [logistica_view.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/web/views/logistica_view.py), con los 5 endpoints ya registrados:
     - `POST /api/logistica/ordenes-del-dia/generar` (acepta `X-Internal-Token` para cron o permiso `orden_dia_generar`).
     - `GET /api/transportista/orden-del-dia` (`orden_dia_ver`).
     - `POST /api/transportista/paradas/<parada_id>/recoger` (`orden_dia_recoger`).
     - `POST /api/transportista/ordenes/<orden_id>/entregar` (`orden_dia_entregar`).
     - `GET /api/estudios/<estudio_id>/ubicacion` (`estudio_ubicacion_ver`).
   - Vista móvil del transportista ya implementada en [OrdenDelDia.jsx](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/frontend/src/pages/transportista/OrdenDelDia.jsx) y conectada en [App.jsx](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/frontend/src/App.jsx).

3. **Seeds e infraestructura transversal reutilizable (Fase 0 — casi completa):**
   - [seed_catalogos.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/core/seeds/seed_catalogos.py): siembra 24 provincias, 5 patologías, 8 `CentroExtraccion` con latitud/longitud y 16 `Feriado` (2026).
   - [estudios/service.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/core/estudios/service.py): `cambiar_estado_estudio(session, estudio, nuevo_estado, usuario_id=None)` con registro obligatorio en `EstudioHistorialEstado`.
   - [almacenamiento/service.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/core/almacenamiento/service.py): `guardar`, `leer` y `borrar` sobre la tabla `archivo` (`"db/<id>"`) — **listo para guardar el CSV y el PDF del Ministerio de Salud sin configurar almacenamiento externo**.
   - [avisos/service.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/core/avisos/service.py): `notificar` y `notificar_rol` con envío de mail integrado — **listo para notificar inasistencias, pérdida de pago o remuestreo**.
   - [calendario.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/core/turnos/calendario.py): `ZONA_ARGENTINA`, `feriados_entre`, `es_dia_habil` y `es_franja_valida` — **listo para reutilizar en validación de retiro FedEx y CRON**.
   - [client.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/frontend/src/api/client.js): ya incluye `api.descargar` y `api.enviarArchivos`.
   - **Pendiente menor en Fase 0:** [seed_usuarios_demo.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/core/seeds/seed_usuarios_demo.py) crea al usuario `transportista@exoma.test`, pero todavía no crea su fila asociada en la tabla `Transportista` ([usuarios/models.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/core/usuarios/models.py#L94-L102)).

---

## 2. Nuevo diagrama de flujo de estados

Con las reglas actualizadas, los estados vinculados a tus tareas quedan así:

```mermaid
stateDiagram-v2
    turno_sacado --> listo_para_retirar: Administrativo marca extracción realizada (reemplaza Telegram)
    turno_sacado --> pagado: CRON diario de inasistencias (menos de 5 inasistencias)
    turno_sacado --> creado: CRON diario de inasistencias (5ta inasistencia / pierde pago)
    listo_para_retirar --> en_camino_laboratorio_central: Transportista recoge parada (ya implementado)
    en_camino_laboratorio_central --> esperando_armado_lote: Transportista llega al Lab Central (ya implementado)
    esperando_armado_lote --> esperando_retiro_lote: Armado automático de Lote (10 o Pompe urgente) + CSV/PDF Ministerio
    esperando_retiro_lote --> en_viaje_a_corea: FedEx invoca URL de retiro (token_retiro)
```

> [!NOTE]
> Se elimina el remuestreo por volumen `< 2 ml`. Solo queda pendiente confirmar con el profesor si se mantiene la posibilidad de remuestreo ante desnaturalización del ADN (en cuyo caso volvería de `esperando_armado_lote` a `pagado`).

---

## 3. Plan de tareas pendientes (actualizado a las nuevas reglas)

### Tarea 1 — Completar Fase 0: Perfil `Transportista` en Seeds (y coordinación de alta)

- **Por qué:** `generar_ordenes_del_dia` en [logistica/service.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/core/logistica/service.py#L81-L85) busca un registro en la tabla `Transportista` para la `provincia_id` de los centros; sin esa fila devuelve `409 SIN_TRANSPORTISTA` aunque exista `transportista@exoma.test` en `Usuario`.
- **Qué hacer:**
  1. En [seed_usuarios_demo.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/core/seeds/seed_usuarios_demo.py), al crear `transportista@exoma.test`, hacer `session.flush()` e insertar su fila en `Transportista(usuario_id=..., provincia_id=...)` (por ejemplo asignado a `"Buenos Aires"` o `"Ciudad Autónoma de Buenos Aires"`).
  2. Coordinar con el equipo quién implementa el endpoint y la pantalla `/administrativo/transportistas` (`transportista_listar`, `transportista_crear`, ya presentes en [seed_permisos.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/core/seeds/seed_permisos.py#L79-L80) y [roles.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/frontend/src/constants/roles.js#L39)). Para envío de credenciales ya existe `clinico/credenciales.py`.

---

### Tarea 2 — Extracción manual por Administrativo (reemplaza el Bot de Telegram)

- **Por qué:** Ya no existe un webhook de Telegram desde el centro tercerizado. Ahora un usuario con rol `administrativo` en el laboratorio central registra manualmente que la extracción fue realizada. Esto encaja directamente con `_estudios_pendientes_con_centro` de [logistica/service.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/core/logistica/service.py#L35-L57), que justamente busca estudios en estado `listo_para_retirar` vinculados a un `Turno` en estado `asistido`.
- **Qué hacer:**
  1. **Permisos ([seed_permisos.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/core/seeds/seed_permisos.py#L62-L82)):** Agregar el permiso `"extraccion_registrar"` al rol `administrativo` (el permiso `"turno_listar"` ya existe en la línea 81).
  2. **Backend (en `backend/src/core/turnos/` y [controllers/turnos.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/web/controllers/turnos.py)):**
     - `GET /api/turnos` (`@require_permission("turno_listar")`): listar turnos filtrando por fecha, estado (`reservado`, `asistido`, `ausente`, `cancelado`) y centro/provincia, devolviendo datos del paciente y del estudio.
     - `POST /api/turnos/<turno_id>/extraccion` (`@require_permission("extraccion_registrar")`):
       - Valida que `turno.estado == EstadoTurno.reservado` y `estudio.estado == EstadoEstudio.turno_sacado`.
       - Cambia `turno.estado = EstadoTurno.asistido`.
       - Llama a `cambiar_estado_estudio(session, estudio, EstadoEstudio.listo_para_retirar, usuario_id=g.usuario.id)`.
  3. **Frontend (`frontend/src/pages/administrativo/Turnos.jsx` + [App.jsx](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/frontend/src/App.jsx)):**
     - Conectar la ruta `/administrativo/turnos` (ya definida en [roles.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/frontend/src/constants/roles.js#L37)).
     - Mostrar tabla de turnos (con filtros por fecha/estado) y un botón **"Marcar extracción realizada"** (con confirmación) en los turnos `reservado`.

---

### Tarea 3 — CRON de Inasistencias Automáticas (reemplaza el registro manual)

- **Por qué:** Según la nueva regla, el administrativo ya no registra inasistencias manualmente: al finalizar el día (o al iniciar el día siguiente), el sistema ejecuta un proceso automático (CRON) que marca como ausentes los turnos reservados cuyo día ya pasó sin haberse registrado la extracción.
- **Qué hacer:**
  1. **Servicio en `backend/src/core/turnos/` (`procesar_inasistencias(session, fecha_corte=None, mail=None)`):**
     - Toma la fecha límite (por defecto, los turnos con `Turno.estado == EstadoTurno.reservado` cuya `fecha_hora` en `ZONA_ARGENTINA` sea anterior al inicio del día actual —o hasta el cierre del día indicado—).
     - Para cada turno vencido sin asistencia:
       - Marca `turno.estado = EstadoTurno.ausente`.
       - Incrementa `estudio.inasistencias += 1`.
       - **Si `estudio.inasistencias < 5`:**
         - Pasa el estudio a `EstadoEstudio.pagado` mediante `cambiar_estado_estudio(session, estudio, EstadoEstudio.pagado, usuario_id=None)` para habilitar un nuevo turno.
         - Notifica al paciente con `avisos_service.notificar(...)` informando la inasistencia y cuántas lleva acumuladas sobre el límite de 5.
       - **Si `estudio.inasistencias == 5`:**
         - Pasa el estudio a `EstadoEstudio.creado` (`usuario_id=None`) y reinicia `estudio.inasistencias = 0` (regla documentada en [base_de_datos.md](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/docs/base_de_datos.md#L56)).
         - Notifica al paciente con `TipoAviso.pago_perdido` vía `avisos_service.notificar(..., mail=mail)` informando que perdió el pago y debe volver a abonar.
  2. **Disparo del CRON (doble vía, igual que `generar_ordenes`):**
     - **Endpoint HTTP:** `POST /api/turnos/procesar-inasistencias` protegido por header `X-Internal-Token` contra `INTERNAL_JOBS_TOKEN` (reutilizando el mismo patrón de `_autorizar_generacion` en [controllers/logistica.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/web/controllers/logistica.py#L32-L48)).
     - **Comando CLI Flask:** registrar `@app.cli.command("procesar-inasistencias")` en `backend/src/web/__init__.py` para poder invocarlo también desde crontab o consola (`poetry run flask --app main:create_app procesar-inasistencias`).
  3. **Tests (`backend/tests/turnos/`):** probar inasistencias 1..4 (vuelve a `pagado` y avisa), 5ta inasistencia (vuelve a `creado`, reinicia contador, `TipoAviso.pago_perdido`), y que no toque turnos `asistido`, `cancelado` ni turnos futuros.

---

### Tarea 4 — Lotes y Envío: Armado Automático, Ministerio de Salud y FedEx / Módulo 10 (9 puntos)

Para probar contra la API real de FedEx en tu `.env`, poné `FEDEX_MODE=real` y completá `FEDEX_USER` y `FEDEX_PASS` con las credenciales de tu grupo (o `grupo00` para pruebas, Slide 20). Mientras tanto, con `FEDEX_MODE=mock` (o vacío con `ADAPTERS_MODE=mock`) podés probar todo offline.

- **Por qué:** Actualmente `registrar_llegada_laboratorio_central` en [logistica/service.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/core/logistica/service.py#L198-L236) deja los estudios en `esperando_armado_lote` y hace `session.commit()`, pero todavía no existe la lógica de `Lote`, Ministerio de Salud ni FedEx.
- **Qué hacer:**
  1. **Adaptadores siguiendo el patrón oficial `backend/src/adapters/`:**
     - `backend/src/adapters/ministerio_salud/` (`interfaz.py`, `mock.py`, `real.py`, `__init__.py` con `crear_adaptador("MINISTERIO_SALUD", ...)`): envía los datos CSV de los pacientes del lote y recibe los bytes del PDF de autorización del Ministerio.
     - `backend/src/adapters/fedex/` (`interfaz.py`, `mock.py`, `real.py`, `__init__.py` con `crear_adaptador("FEDEX", ...)`): recibe día, hora y URL callback del lote (`.../api/webhooks/fedex/retiro/<token_retiro>`), y retorna la URL de seguimiento (`fedex_url_seguimiento`).
     - Agregar las variables de entorno correspondientes (`MINISTERIO_SALUD_MODE/API_URL/API_KEY`, `FEDEX_MODE/API_URL/API_KEY`, `BACKEND_URL`) en [backend/.env.example](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/.env.example).
  2. **Armado automático de lotes en `backend/src/core/logistica/lotes.py` (o en `logistica/service.py`):**
     - Función `intentar_armar_lotes(session, ministerio_adapter=None)`:
       - Consulta estudios con `estado == EstadoEstudio.esperando_armado_lote` y `lote_id.is_(None)`, priorizando `es_pompe_urgente == True` y orden FIFO (`created_at`).
       - Mientras haya `>= 10` estudios disponibles **o** exista al menos un estudio con `es_pompe_urgente == True`:
         - Toma hasta 10 estudios y crea el `Lote` (`es_urgente = any(e.es_pompe_urgente ...)`), vinculando `estudio.lote_id = lote.id`.
         - Genera el archivo CSV de los pacientes del lote y lo guarda con `almacenamiento.guardar(session, csv_bytes, "text/csv", ...)` en `lote.csv_url`.
         - Envía el CSV al adaptador del Ministerio de Salud; guarda el PDF devuelto con `almacenamiento.guardar(session, pdf_bytes, "application/pdf", ...)` en `lote.autorizacion_pdf_url`.
         - Sella el lote (`lote.sellado_at = now()`) y cambia `lote.estado = EstadoLote.esperando_retiro` (cumpliendo el `CheckConstraint("sellado_at IS NULL OR autorizacion_pdf_url IS NOT NULL")` de [logistica/models.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/core/logistica/models.py#L36)).
     - **Conexión clave:** Invocar `intentar_armar_lotes(session)` al final de `registrar_llegada_laboratorio_central` en [logistica/service.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/core/logistica/service.py#L234) dentro de la misma unidad de trabajo.
  3. **Programación y retiro de FedEx:**
     - `programar_retiro_fedex(session, lote_id, fecha_hora, fedex_adapter=None)`:
       - Verifica que `lote.estado == EstadoLote.esperando_retiro` y `lote.sellado_at is not None`.
       - Valida que `fecha_hora` caiga en día hábil y franja de **lunes a viernes, 9 a 18 hs, sin feriados** reutilizando `feriados_entre` y `es_dia_habil` de [calendario.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/core/turnos/calendario.py).
       - Llama a `fedex_adapter.programar_retiro(...)` con la URL pública basada en `lote.token_retiro` (nunca exponiendo `lote.id`, según [base_de_datos.md](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/docs/base_de_datos.md#L45)) y guarda `retiro_programado_at` y `fedex_url_seguimiento`.
     - `registrar_retiro_fedex_por_token(session, token_retiro)`:
       - Busca el `Lote` por `token_retiro`, verifica `EstadoLote.esperando_retiro`, lo pasa a `EstadoLote.en_viaje_a_corea` y actualiza todos sus `Estudio` a `EstadoEstudio.en_viaje_a_corea` con `cambiar_estado_estudio(..., usuario_id=None)`.
  4. **Controladores y Vistas (en [controllers/logistica.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/web/controllers/logistica.py) o `lotes.py`):**
     - `GET /api/lotes` (`@require_permission("lote_listar")`): lista los lotes con estado, urgencia, cantidad de muestras, links a documentos y estudios asociados.
     - `GET /api/lotes/<lote_id>/csv` y `GET /api/lotes/<lote_id>/autorizacion.pdf` (`@require_permission("lote_listar")`): leen de `almacenamiento.leer` para descargar con `api.descargar`.
     - `POST /api/lotes/<lote_id>/programar-retiro` (`@require_permission("lote_programar_retiro")`).
     - `POST /api/webhooks/fedex/retiro/<token_retiro>`: endpoint público autenticado por posesión del UUID `token_retiro`.
  5. **Frontend (`frontend/src/pages/administrativo/Lotes.jsx` + [App.jsx](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/frontend/src/App.jsx)):**
     - Conectar `/administrativo/lotes` (ya definido en [roles.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/frontend/src/constants/roles.js#L38)).
     - Mostrar muestras esperando armado de lote, tabla de lotes con chip de **Urgente (Pompe < 4m)**, descarga de CSV y PDF del Ministerio (`api.descargar`), modal/formulario para programar retiro con FedEx y (en modo desarrollo/mock) botón **"Simular retiro de FedEx"** llamando al endpoint del `token_retiro`.

---

### Tarea 5 — Cierre de Logística en UI Administrativo (Mapa de seguimiento + Generar Orden del Día)

- **Por qué:** El backend `GET /api/estudios/<estudio_id>/ubicacion` y `POST /api/logistica/ordenes-del-dia/generar` ya están terminados en [controllers/logistica.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/web/controllers/logistica.py), y el componente [Mapa.jsx](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/frontend/src/components/Mapa.jsx) ya soporta `transportista` + `recorrido`, pero ninguna pantalla de Administrativo los muestra todavía.
- **Qué hacer:**
  - Incorporar un botón **"Generar órdenes del día"** en la interfaz del administrativo (por ejemplo en `/administrativo/turnos` o `/administrativo/estudios`) usando el permiso `orden_dia_generar`.
  - Integrar la vista/modal de seguimiento en `<Mapa />` para estudios en estado `en_camino_laboratorio_central` consumiendo `GET /api/estudios/<estudio_id>/ubicacion` (en `/administrativo/estudios` una vez que esté la pantalla o en un componente compartido).

---

### Tarea 6 — Ajuste sobre Muestra y Remuestreo

- **Qué cambia:** Se descarta el formulario/endpoint para cargar los mililitros del tubo (`Estudio.volumen_ml`) y el remuestreo automático por volumen `< 2 ml`. No debes implementar ese flujo en backend ni en frontend.
- *(Solo si el profesor confirma que sigue existiendo remuestreo manual por desnaturalización de ADN, quedaría un botón simple usando `@require_permission("remuestreo_notificar")` para devolver el estudio a `pagado` y emitir `TipoAviso.remuestreo`).*

---

## 4. Tabla resumen de archivos pendientes

| Capa | Archivo | Acción | Propósito |
|---|---|---|---|
| **Seeds** | [seed_usuarios_demo.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/core/seeds/seed_usuarios_demo.py) | Modificar | Agregar perfil `Transportista` a `transportista@exoma.test`. |
| **Seeds** | [seed_permisos.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/core/seeds/seed_permisos.py) | Modificar | Agregar permiso `extraccion_registrar` a `administrativo`. |
| **Config** | [.env.example](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/.env.example) | Modificar | Variables para `MINISTERIO_SALUD_*`, `FEDEX_*` y `BACKEND_URL`. |
| **Adapters** | `backend/src/adapters/ministerio_salud/` y `fedex/` | Crear | Adaptadores `mock` y `real` con `crear_adaptador`. |
| **Backend Core** | `backend/src/core/turnos/` (`service.py`, etc.) | Modificar | Listar turnos admin, marcar extracción (`asistido` + `listo_para_retirar`) y CRON `procesar_inasistencias`. |
| **Backend Core** | [logistica/service.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/core/logistica/service.py) / `lotes.py` | Modificar / Crear | Armado automático/urgente de lotes (conectado a llegada al lab central), CSV/PDF Ministerio y retiro FedEx. |
| **Backend Web** | [turnos.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/web/controllers/turnos.py), [logistica.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/web/controllers/logistica.py), `views/` y `__init__.py` | Modificar | Endpoints de turnos admin, extracción, CRON inasistencias (token + CLI), lotes y webhook FedEx. |
| **Tests** | `backend/tests/turnos/` y `backend/tests/logistica/` | Crear / Ampliar | Tests de extracción manual, CRON de inasistencias (1..4 y 5ta), lotes normales/Pompe urgente y retiro FedEx. |
| **Frontend** | `frontend/src/pages/administrativo/Turnos.jsx` | Crear | Lista de turnos para administrativo + botón "Marcar extracción realizada" + generar orden del día. |
| **Frontend** | `frontend/src/pages/administrativo/Lotes.jsx` | Crear | Gestión de lotes, descarga CSV/PDF del Ministerio, programar FedEx y simular retiro. |
| **Frontend** | [App.jsx](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/frontend/src/App.jsx) | Modificar | Conectar `/administrativo/turnos` y `/administrativo/lotes` (más vista de ubicación en mapa si aplica). |

---

## 5. Qué debes aclarar o averiguar con el profesor y el equipo

Antes de cerrar la implementación de estas tareas, conviene confirmar los siguientes puntos:

### Con el profesor / cliente
1. **Remuestreo por desnaturalización del ADN:** Al descartarse el control de mililitros (`< 2 ml`), ¿se elimina por completo el caso de uso de remuestreo, o el administrativo todavía puede notificar un remuestreo si la muestra física llega desnaturalizada/dañada al laboratorio central?
2. **Ventana para marcar la extracción realizada vs. CRON de inasistencias:**
   - ¿El administrativo puede marcar la extracción como realizada en cualquier momento del día del turno, o únicamente después de pasada la `fecha_hora` del turno?
   - ¿El CRON de inasistencias debe correr únicamente al cierre del día (ej. después de las 18:00 hs o al inicio del día hábil siguiente para todos los turnos `reservado` de días anteriores)?
3. **Reglas de negocio en la 5ta inasistencia:**
   - Cuando el estudio vuelve al estado `creado` por 5ta inasistencia y el paciente pierde el pago: ¿se mantiene el `Presupuesto` ya emitido para que vuelva a abonar directamente, o debe emitirse uno nuevo?
   - ¿Qué ocurre si el paciente había obtenido cobertura parcial o total de **Obra Social** antes de sacar los turnos? ¿La 5ta inasistencia también le hace perder la autorización o solo aplica a pagos particulares?
   - Confirmar que al volver a `creado` se reinicia el contador `estudio.inasistencias = 0` (tal como asume [base_de_datos.md](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/docs/base_de_datos.md#L56)).
4. **Forma de ejecución esperada para el CRON:**
   - En [controllers/logistica.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/TTPS/TTPS/backend/src/web/controllers/logistica.py#L32-L37) el grupo ya adoptó el patrón de endpoint protegido con `X-Internal-Token` (`INTERNAL_JOBS_TOKEN`) pensado para un cron externo. Conviene confirmar si al profesor le alcanza con ese patrón + comando CLI de Flask (`flask procesar-inasistencias`), o si espera un scheduler corriendo dentro de la app (como APScheduler) o un cron de sistema operativo/Render.
5. **Contratos de APIs externas (Ministerio de Salud y Módulo 10 FedEx):**
   - **Ministerio de Salud:** ¿Qué columnas exactas y formato (separador, encoding, cabecera) espera el CSV del lote, y qué endpoint/formato devuelve el PDF de autorización?
   - **Módulo 10 (FedEx):** ¿Qué campos exactos espera la petición para programar el retiro (ej. formato de fecha/hora, dirección del laboratorio central, URL callback) y qué método HTTP (`POST` o `GET`) usa FedEx al invocar la URL con `token_retiro`?
6. **Casos borde en el armado de lotes:**
   - Si llega al laboratorio central un estudio con **Pompe urgente (`< 4 meses`)** y en ese momento no hay otras muestras en `esperando_armado_lote`, ¿se arma y sella inmediatamente un lote de **1 sola muestra**?
   - Si en una misma entrega del transportista llegan, por ejemplo, 12 muestras juntas, ¿se arma automáticamente 1 lote de 10 y las 2 restantes quedan en `esperando_armado_lote` (a menos que alguna sea Pompe urgente)?

### Con tus 3 compañeros de equipo
- **Con Persona 3 (Turnos):** Definir si el CRON de inasistencias lo implementás vos dentro del módulo `turnos` y confirmar que no estén tocando los mismos archivos en paralelo.
- **Con quien haga Administrativo:** Definir quién implementa `/administrativo/transportistas` (`GET/POST /api/transportistas`) y `/administrativo/estudios` (donde iría el botón **"Ver ubicación en mapa"** que ya tiene backend listo en `GET /api/estudios/<id>/ubicacion`).
