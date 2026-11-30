Para implementar el módulo de entregas (Modo Kiosco) de la **Etapa 2**, en el backend (`admin/`) fue necesario **agregar un endpoint nuevo** y **modificar los endpoints, esquemas y servicios de entregas** existentes:

---

### 1. Nuevo endpoint de estado de la API (`GET /api/health`)
- **Archivos:** [datos_generales.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/admin/src/web/controllers/datos_generales.py) y [web/__init__.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/admin/src/web/__init__.py#L110) (`health_bp`).
- **Para qué se agregó:** Para que el Modo Kiosco pueda verificar periódicamente cada 30 segundos si la API está conectada (`200`), en mantenimiento (`503` por el `@before_request`) o caída/sin red, y mostrar el banner de *"Sin conexión con el servidor"* o la pantalla de mantenimiento.

---

### 2. Modificaciones en el módulo de Entregas (`GET /api/deliveries` y `POST /api/deliveries`)

1. **Controlador [entregas.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/admin/src/web/controllers/entregas.py):**
   - **Registro múltiple y validaciones por solicitud (`POST /api/deliveries`):** Se adaptó `registrar_entrega()` para recibir una lista de `solicitudes` en una misma operación (soporte para retiro grupal o varias comidas de una persona), validar que el sector esté activo (`409`), detectar si alguna solicitud ya fue entregada devolviendo `persona` y `comida` en el `409`, verificar que esté autorizada y sea de la fecha actual (`400`), y manejar tanto retirador registrado (`retirador_id`) como tercero (`nombre_retirador` + `dni_retirador`).
   - **Formato de fecha de respuesta:** Se corrigió la respuesta de `POST /api/deliveries` para devolver `fecha.isoformat()` y que el frontend pueda mostrar la hora exacta correctamente.

2. **Esquemas Marshmallow ([schemas/entregas.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/admin/src/web/schemas/entregas.py)):**
   - Se cambió `unknown = EXCLUDE` en `RegistrarEntrega` para ignorar campos extra del payload (como el menú) sin rechazar el request.
   - Se ajustaron los campos devueltos en `RetornarEntregas` (por ejemplo `personal_apellido`, `retirador_apellido`, `nombre_retirador`) y `FiltrosEntrega` (`pag`, `comida_id`, `sector_id`, `fecha`) para el modal *"Entregas del turno"*.

3. **Servicios y consultas ([services/pedidos.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/admin/src/core/services/pedidos.py)):**
   - Se agregó `get_solicitudes_para_entrega()` para validar en bloque todas las solicitudes de una entrega.
   - Se actualizó `registrar_entrega()` para guardar `nombre_retirador` junto con `(DNI)` respetando el límite de 40 caracteres en la columna de la BD.
   - Se ajustó `obtener_entregas()` para devolver también los apellidos de personal y retirador en el listado paginado.

---

### 3. Datos iniciales para pruebas (`seeds.py`)
- Se actualizaron las seeds ([seeds.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/admin/src/core/seeds.py)) para cargar pedidos autorizados del día, permisos del rol *Sector Comedor* y datos de prueba para poder demostrar el Modo Kiosco funcionando.