# Guía de Estudio — Dependencias del Trabajo Integrador

Este documento recopila las **39 dependencias** declaradas en el sistema: **12** en el backend Python/Poetry ([pyproject.toml](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/admin/pyproject.toml)) y **27** en el portal frontend Vue 3/npm ([package.json](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/package.json): 14 de producción y 13 de desarrollo).

---

## 1. Tabla resumen de todas las dependencias

| Dependencia                   | Ámbito         | Versión           | Función breve                                                                     |
| :---------------------------- | :------------- | :---------------- | :-------------------------------------------------------------------------------- |
| `flask`                       | Backend        | `>=3.1.3,<4.0.0`  | Microframework web para la app privada (Jinja) y la API REST.                     |
| `flask-sqlalchemy-lite`       | Backend        | `>=0.2.1,<0.3.0`  | Integra SQLAlchemy 2 con el ciclo de vida y configuración de Flask.               |
| `sqlalchemy`                  | Backend        | `>=2.1.4,<3.0.0`  | ORM y constructor de consultas SQL seguras para PostgreSQL.                       |
| `psycopg[binary]`             | Backend        | `>=3.3.6,<4.0.0`  | Driver nativo de PostgreSQL (v3) usado por SQLAlchemy para conectarse a la BD.    |
| `flask-session`               | Backend        | `>=0.8.0,<0.9.0`  | Almacena las sesiones de la aplicación privada del lado del servidor.             |
| `marshmallow`                 | Backend        | `>=4,<5`          | Valida datos de entrada (JSON/query) y serializa respuestas en la API.            |
| `pyjwt`                       | Backend        | `>=2.15.1,<3.0.0` | Genera, firma y verifica tokens JWT para autenticar el portal Vue.                |
| `flask-cors`                  | Backend        | `>=6.0.5,<7.0.0`  | Habilita peticiones *cross-origin* (CORS) desde el portal hacia `/api/*`.         |
| `python-dotenv`               | Backend        | `>=1.2.4,<2.0.0`  | Carga variables de entorno desde el archivo `.env` al entorno Python.             |
| `google-auth`                 | Backend        | `>=2.62.1,<3.0.0` | Verifica criptográficamente en backend los ID tokens de Google Sign-In.           |
| `requests`                    | Backend        | `>=2.34.2,<3.0.0` | Cliente HTTP usado como transporte por `google-auth` para validar tokens.         |
| `pytest`                      | Backend (Test) | `>=9.1.1,<10.0.0` | Framework para ejecutar pruebas automatizadas en Python.                          |
| `vue`                         | Frontend       | `rc` (3.5.x)      | Framework progresivo SPA con reactividad por Proxies y Composition API.           |
| `vue-router`                  | Frontend       | `^5.4.0`          | Gestiona rutas SPA, parámetros y guardias de navegación por rol.                  |
| `pinia`                       | Frontend       | `^4.0.3`          | Store global reactivo para compartir el estado de sesión y usuario.               |
| `pinia-plugin-persistedstate` | Frontend       | `^4.7.1`          | Persiste automáticamente el estado de Pinia en `localStorage`.                    |
| `axios`                       | Frontend       | `^1.21.0`         | Cliente HTTP basado en promesas con interceptores para JWT y errores `401`.       |
| `@formkit/vue`                | Frontend       | `^2.5.0`          | Librería de formularios declarativos con validaciones en el cliente.              |
| `@formkit/i18n`               | Frontend       | `^2.5.0`          | Traducciones al español (`es`) para los mensajes de validación de FormKit.        |
| `@formkit/themes`             | Frontend       | `^2.5.0`          | Estilos visuales base (`genesis`) para los campos de FormKit.                     |
| `primevue`                    | Frontend       | `3.53.1`          | Biblioteca de componentes UI (usada para el calendario de selección múltiple).    |
| `@primeuix/themes`            | Frontend       | `^3.1.1`          | Paquete de temas de PrimeVue v4 instalado en `package.json` (ver detalle).        |
| `chart.js`                    | Frontend       | `^4.6.1`          | Motor de gráficos en `<canvas>` para barras y líneas de reportes.                 |
| `vue-chartjs`                 | Frontend       | `^5.3.4`          | Wrapper oficial para usar gráficos de `chart.js` como componentes Vue.            |
| `vue3-google-login`           | Frontend       | `^2.1.4`          | Integra Google Identity Services (botón "Iniciar sesión con Google") en Vue 3.    |
| `vue3-toastify`               | Frontend       | `^0.2.9`          | Muestra notificaciones *toast* no bloqueantes (éxito, error, aviso, info).        |
| `vite`                        | Frontend (Dev) | `^8.2.2`          | Servidor de desarrollo rápido (HMR) y empaquetador de producción.                 |
| `@vitejs/plugin-vue`          | Frontend (Dev) | `^6.0.8`          | Plugin de Vite para compilar archivos Single File Component (`.vue`).             |
| `vite-plugin-vue-devtools`    | Frontend (Dev) | `^8.2.1`          | Integra Vue DevTools directamente en Vite durante el desarrollo.                  |
| `eslint`                      | Frontend (Dev) | `^10.10.0`        | Linter estático para detectar errores y malas prácticas en JS y Vue.              |
| `@eslint/js`                  | Frontend (Dev) | `^10.0.1`         | Reglas base recomendadas oficiales de ESLint para JavaScript.                     |
| `eslint-plugin-vue`           | Frontend (Dev) | `~10.11.0`        | Reglas específicas de ESLint para plantillas y scripts de Vue 3.                  |
| `vue-eslint-parser`           | Frontend (Dev) | `^10.4.1`         | Parser que permite a ESLint analizar archivos `.vue`.                             |
| `globals`                     | Frontend (Dev) | `^17.12.0`        | Define variables globales del navegador (`window`, `document`, etc.) para ESLint. |
| `oxlint`                      | Frontend (Dev) | `~1.82.0`         | Linter ultrarrápido escrito en Rust para chequeos de corrección previos a ESLint. |
| `eslint-plugin-oxlint`        | Frontend (Dev) | `~1.82.0`         | Desactiva en ESLint reglas que ya verifica `oxlint` según `.oxlintrc.json`.       |
| `prettier`                    | Frontend (Dev) | `3.9.6`           | Formateador automático de código (comillas, punto y coma, ancho de línea).        |
| `eslint-config-prettier`      | Frontend (Dev) | `^10.1.8`         | Desactiva reglas de formato en ESLint para evitar conflictos con Prettier.        |
| `npm-run-all2`                | Frontend (Dev) | `^9.0.3`          | Permite ejecutar scripts npm en secuencia (`run-s`) en el comando `lint`.         |

---

## 2. Detalle de dependencias y ejemplos reales en el sistema

### A. Backend — Python / Poetry (`admin/pyproject.toml`)

#### `flask`
- **Función:** Microframework web WSGI en Python que coordina todo el backend. Se encarga de enrutar peticiones HTTP (tanto las rutas HTML de la aplicación privada de Administración renderizadas con Jinja como los endpoints JSON de la API REST organizados en *Blueprints*), gestionar el ciclo request/response, registrar *hooks* globales (`before_request`) y manejar errores HTTP.
- **Ejemplo en el sistema:** En [__init__.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/admin/src/web/__init__.py#L66-L111), `create_app()` instancia `Flask`, registra los *error handlers* (`400`, `401`, `403`, `404`, `409`, `500`), registra todos los `Blueprint` (`api_auth_bp`, `entregas_bp`, `pedidos_bp`, `autorizaciones_bp`, `summaries_bp`, etc.) y define `@app.before_request` (`controlar_mantenimiento`) para responder `503` en la API cuando el sitio está en mantenimiento.

#### `flask-sqlalchemy-lite`
- **Función:** Extensión ligera que integra SQLAlchemy 2 con Flask. Lee la configuración `SQLALCHEMY_ENGINES` de la aplicación Flask y administra la creación del *engine* y el ciclo de vida de `db.session` por cada petición HTTP, evitando conexiones huérfanas.
- **Ejemplo en el sistema:** En [database.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/admin/src/core/database.py#L1-L8) se crea la instancia `db = SQLAlchemy()` y `init_app(app)` la enlaza con Flask; luego todos los servicios importan `db.session` desde ahí para ejecutar consultas, commits y rollbacks.

#### `sqlalchemy`
- **Función:** ORM (*Object-Relational Mapper*) y constructor de consultas SQL. Permite mapear clases Python a tablas de PostgreSQL mediante `DeclarativeBase` y tipado `Mapped` / `mapped_column`, gestionar relaciones (`relationship`) y construir consultas parametrizadas (`select(...)`) que previenen inyecciones SQL.
- **Ejemplo en el sistema:** En [solicitud.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/admin/src/core/models/pedidos/solicitud.py#L14-L71) define la entidad `Solicitud` y sus claves foráneas hacia `Pedido`, `Personal`, `Menu`, `Comida` y `EstadoSolicitud`; y en [pedidos.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/admin/src/core/services/pedidos.py#L45-L67) ejecuta consultas con `select(...)`, `join(...)` y `exists()`.

#### `psycopg[binary]`
- **Función:** Adaptador y driver oficial de PostgreSQL para Python (versión 3, con binarios precompilados). Es el encargado de la comunicación de bajo nivel entre SQLAlchemy y el motor PostgreSQL 16 (conexiones TCP, envío de sentencias y parseo de tipos).
- **Ejemplo en el sistema:** No se importa manualmente en los controladores porque SQLAlchemy lo selecciona a través del prefijo del dialecto en [config.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/admin/src/web/config.py#L27-L29): `'default': f'postgresql+psycopg://{DB_USER}:{DB_PASSWORD}@{DB_HOST}:{DB_PORT}/{DB_NAME}'`.

#### `flask-session`
- **Función:** Reemplaza las cookies firmadas por defecto de Flask por sesiones almacenadas **del lado del servidor** (en disco en este proyecto). El navegador solo recibe una cookie con el ID de sesión (`HttpOnly` y `SameSite='Lax'`), manteniendo los datos reales de sesión fuera del alcance del cliente.
- **Ejemplo en el sistema:** En [__init__.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/admin/src/web/__init__.py#L31-L74) se inicializa `session_ext = Session()` con `session_ext.init_app(app)`, usando `SESSION_TYPE = 'filesystem'` y expiración de 1 hora definidas en [config.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/admin/src/web/config.py#L7-L10), para autenticar al Administrador en [auth.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/admin/src/web/controllers/auth.py#L50-L52).

#### `marshmallow`
- **Función:** Librería para validar, deserializar datos entrantes (`schema.load(...)`) y serializar objetos/diccionarios de salida a JSON (`schema.dump(...)`). Permite declarar tipos obligatorios, rangos, longitudes, validadores personalizados y rechazar campos desconocidos (`unknown = RAISE`) devolviendo mensajes de error estructurados.
- **Ejemplo en el sistema:** En [entregas.py (schema)](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/admin/src/web/schemas/entregas.py#L5-L16), `RegistrarEntrega` valida `solicitudes`, `retirador_id`, `nombre_retirador` y `dni_retirador` antes de procesar `POST /api/deliveries`; si falla, el controlador en [entregas.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/admin/src/web/controllers/entregas.py#L187-L189) captura `MarshmallowError` y responde HTTP `400`.

#### `pyjwt`
- **Función:** Implementación en Python del estándar **JSON Web Token (JWT)**. Permite crear tokens firmados criptográficamente con una clave secreta y fecha de expiración (`exp`), así como decodificarlos y validar su firma y vigencia en cada petición sin guardar estado en la base de datos.
- **Ejemplo en el sistema:** En [utils/auth.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/admin/src/web/utils/auth.py#L60-L80) y [L112-L120](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/admin/src/web/utils/auth.py#L112-L120), `generar_token()` usa `jwt.encode(...)` con algoritmo `HS256`, `SECRET_KEY` y 4 horas de validez, y `obtener_usuario_de_token()` valida cada request Bearer capturando `jwt.ExpiredSignatureError` y `jwt.InvalidTokenError` para devolver `401`.

#### `flask-cors`
- **Función:** Gestiona las cabeceras HTTP de **Cross-Origin Resource Sharing (CORS)** para permitir que el navegador autorice peticiones desde el origen del portal Vue (`http://localhost:5173` en desarrollo o el dominio productivo) hacia la API Flask en otro origen/puerto, incluyendo las peticiones *preflight* `OPTIONS` y el header `Authorization`.
- **Ejemplo en el sistema:** En [__init__.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/admin/src/web/__init__.py#L69-L71) se configura `CORS(app, resources={r"/api/*": {"origins": app.config["CORS_ORIGINS"]}}, methods=["GET", "POST", "DELETE", "PATCH", "PUT"], allow_headers=["Content-Type", "Authorization"])`.

#### `python-dotenv`
- **Función:** Lee pares clave-valor desde un archivo `.env` local y los carga como variables de entorno del proceso (`os.environ`). Evita dejar credenciales de base de datos, `SECRET_KEY` o `OIDC_CLIENT_ID` escritas fijas en el código fuente.
- **Ejemplo en el sistema:** Flask y la configuración en [config.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/admin/src/web/config.py#L5-L26) consumen mediante `os.environ.get(...)` y `os.getenv(...)` las variables definidas en `admin/.env` (`SECRET_KEY`, `DB_USER`, `DB_PASSWORD`, `OIDC_CLIENT_ID`, etc.).

#### `google-auth`
- **Función:** SDK oficial de autenticación de Google para Python. Permite verificar en el servidor la autenticidad de un **ID Token** emitido por Google Identity Services: comprueba la firma criptográfica contra las claves públicas de Google, el emisor, que el token no esté vencido y que la audiencia coincida con el Client ID de la aplicación.
- **Ejemplo en el sistema:** En [controllers/auth.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/admin/src/web/controllers/auth.py#L146-L150), el endpoint `POST /api/auth/google` ejecuta `id_token.verify_oauth2_token(token_google, requests.Request(), current_app.config["OIDC_CLIENT_ID"])` antes de buscar al usuario por su email y emitir el JWT propio.

#### `requests`
- **Función:** Librería cliente HTTP sincrónica para Python. En este proyecto actúa como capa de transporte de red utilizada por `google-auth` para descargar y cachear los certificados públicos de Google necesarios al verificar los ID tokens.
- **Ejemplo en el sistema:** En [controllers/auth.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/admin/src/web/controllers/auth.py#L2) se importa `from google.auth.transport import requests` y en la [línea 148](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/admin/src/web/controllers/auth.py#L148) se pasa `requests.Request()` a `verify_oauth2_token`.

#### `pytest`
- **Función:** Framework de testing en Python para escribir y ejecutar pruebas unitarias y de integración mediante aserciones simples, *fixtures* y descubrimiento automático de tests.
- **Ejemplo en el sistema:** Está declarado en el grupo opcional `test` de [pyproject.toml](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/admin/pyproject.toml#L31-L34) (`poetry run pytest`) para correr la suite ubicada bajo `admin/tests/`.

> [!NOTE]
> **Dependencias transitivas que trae `flask` y usás directamente en el código:**
> Aunque no figuran aparte en `pyproject.toml` porque son parte del núcleo de `flask`, el backend usa **Jinja2** para los templates HTML de la app privada (`admin/src/web/templates/`), **Werkzeug** (`generate_password_hash` y `check_password_hash` en [services/auth.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/admin/src/core/services/auth.py#L1-L17)) y **Click** (`@app.cli.command('seeds')` en [__init__.py](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/admin/src/web/__init__.py#L4)).

---

### B. Frontend — Dependencias de producción (`portal/package.json`)

#### `vue`
- **Función:** Framework JavaScript para construir la interfaz de usuario como una *Single Page Application* (SPA). Provee el sistema de reactividad basado en **Proxies** (`ref`, `computed`, `watch`), el ciclo de vida de componentes (`onMounted`, `onUnmounted`), plantillas declarativas (`v-if`, `v-for`, `v-model`) y la **Composition API** con `<script setup>`.
- **Ejemplo en el sistema:** En [main.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/main.js#L3-L58) `createApp(App)` monta la aplicación en `#app`, y todas las vistas (como [KioskDeliveryView.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/views/entregas/KioskDeliveryView.vue#L1-L40)) usan `<script setup>`, `ref`, `computed` y `onMounted`.

#### `vue-router`
- **Función:** Enrutador oficial para Vue 3. Sincroniza la URL del navegador (mediante History API con `createWebHistory`) con los componentes de cada vista sin recargar la página, y permite adjuntar metadatos por ruta y definir **guardias de navegación** (`beforeEach`) para controlar autenticación y roles.
- **Ejemplo en el sistema:** En [router/index.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/router/index.js#L178-L228) define rutas protegidas con `meta: { requiresAuth: true, roles: [...], kioskMode: true }` (como `/kiosco`) y el guardia global `router.beforeEach` que redirige a `/unauthorized` si no hay sesión o el rol no tiene permiso.

#### `pinia`
- **Función:** Gestor de estado global oficial para Vue 3. Centraliza datos reactivos compartidos entre múltiples vistas y componentes (como la sesión del usuario autenticado) evitando pasar props por múltiples niveles.
- **Ejemplo en el sistema:** Se registra en [main.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/main.js#L30-L32) y se define en [user.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/stores/user.js#L3-L30) (`useAuthStore`) con el estado `isLoggued` y `usuario`, y las acciones `setAuth` y `removeAuth`, consumido luego por `Header.vue`, `LoginView.vue`, `router/index.js` y `KioskDeliveryView.vue`.

#### `pinia-plugin-persistedstate`
- **Función:** Plugin para Pinia que sincroniza automáticamente el estado de un *store* con el almacenamiento del navegador (`localStorage` por defecto), evitando que el estado en memoria se pierda cuando el usuario recarga la página (`F5`).
- **Ejemplo en el sistema:** Se conecta a Pinia en [main.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/main.js#L6) (`pinia.use(piniaPluginPersistedstate)`) y se activa con `persist: true` en [user.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/stores/user.js#L29), guardando el estado bajo la clave `auth` en `localStorage`.

#### `axios`
- **Función:** Cliente HTTP basado en promesas para el navegador. Permite crear una instancia centralizada con `baseURL`, serializar parámetros de query automáticamente, manejar respuestas binarias (`blob` para CSV) e interceptar globalmente peticiones y respuestas para inyectar headers y manejar errores HTTP de forma uniforme.
- **Ejemplo en el sistema:** En [api.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/services/api.js#L10-L53) crea `apiService` apuntando a `VITE_API_URL`; su interceptor de *request* agrega `Authorization: Bearer <token>` y su interceptor de *response* cierra la sesión y redirige a `/login` ante un `401`. Todos los archivos de `portal/src/services/` (como [deliveries.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/services/deliveries.js)) usan `apiService`.

#### `@formkit/vue`
- **Función:** Framework de formularios para Vue 3 que simplifica la construcción de inputs, selects y botones de envío, incorporando validación declarativa del lado del cliente (`validation="required|email"`, `between`, `alpha_spaces`, etc.) y mensajes de error junto a cada campo.
- **Ejemplo en el sistema:** Registrado globalmente en [main.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/main.js#L9) y utilizado en formularios como [LoginView.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/views/LoginView.vue#L65-L88), [RegisterPersonnelView.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/views/personnel/RegisterPersonnelView.vue#L65-L109) y [CupoCreateView.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/views/cupos/CupoCreateView.vue#L52-L61).

#### `@formkit/i18n`
- **Función:** Paquete oficial de internacionalización de FormKit con las traducciones predefinidas de sus reglas de validación y etiquetas a distintos idiomas.
- **Ejemplo en el sistema:** En [main.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/main.js#L10) se importa `{ es } from "@formkit/i18n"` y se configura `locales: { es }, locale: 'es'` (líneas 39–40) para que los errores de validación se muestren en español.

#### `@formkit/themes`
- **Función:** Provee los estilos CSS listos para usar de FormKit (el tema visual *Genesis*) para inputs, etiquetas, estados de foco y mensajes de error.
- **Ejemplo en el sistema:** Se importa en [main.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/main.js#L11) (`import '@formkit/themes/genesis'`) y luego cada vista personaliza los colores mediante variables CSS `--fk-*` (por ejemplo en [CupoCreateView.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/views/cupos/CupoCreateView.vue#L80-L89)).

#### `primevue`
- **Función:** Librería extensa de componentes UI accesibles para Vue 3. En este proyecto se utiliza específicamente para resolver la selección múltiple de fechas con fecha mínima (corte de pedidos) mediante su componente de calendario.
- **Ejemplo en el sistema:** Se registra en [main.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/main.js#L13-L21) con el tema `aura-light-cyan` y se utiliza `<Calendar v-model="fechas" selectionMode="multiple" :minDate="minDate" />` en [RegisterRequestView.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/views/requests/RegisterRequestView.vue#L10) (línea 341) y [UpdateRequestView.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/views/requests/UpdateRequestView.vue#L371).

#### `@primeuix/themes`
- **Función:** Sistema de temas basado en tokens de diseño introducido para PrimeVue v4.
- **Ejemplo en el sistema:** Figura instalado en [package.json](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/package.json#L19), pero como el proyecto utiliza `primevue` `3.53.1` (v3), en [main.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/main.js#L14) se carga directamente la hoja CSS clásica de PrimeVue v3 (`primevue/resources/themes/aura-light-cyan/theme.css`) y no se importa `@primeuix/themes` en el código fuente.

#### `chart.js`
- **Función:** Librería de visualización de datos en `<canvas>` HTML5 que dibuja gráficos responsivos (de barras, líneas, etc.) con ejes, leyendas y *tooltips* interactivos. Permite registrar solo los módulos necesarios (*tree-shaking*).
- **Ejemplo en el sistema:** En [ReportsView.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/views/ReportsView.vue#L16-L39) se importan y registran en `ChartJS.register(...)` los elementos `BarElement`, `LineElement`, `PointElement`, `CategoryScale`, `LinearScale`, `Title`, `Tooltip` y `Legend`.

#### `vue-chartjs`
- **Función:** Adaptador oficial que envuelve a `chart.js` como componentes reactivos de Vue (`<Bar>`, `<Line>`, etc.), actualizando los gráficos automáticamente cuando cambian las propiedades computadas de datos o filtros.
- **Ejemplo en el sistema:** En [ReportsView.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/views/ReportsView.vue#L28) importa `{ Bar, Line }` y los renderiza entre las [líneas 898 y 948](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/views/ReportsView.vue#L898-L948) para mostrar solicitudes, autorizaciones, entregas, distribución por sector/menú y evolución temporal.

#### `vue3-google-login`
- **Función:** Wrapper para Vue 3 de **Google Identity Services**. Carga el script de Google con el `clientId` de la aplicación, renderiza el botón oficial de inicio de sesión con Google y entrega en un *callback* el `credential` (ID token JWT firmado por Google) para enviarlo al backend.
- **Ejemplo en el sistema:** Se inicializa en [main.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/main.js#L54-L56) leyendo `import.meta.env.VITE_GOOGLE_CLIENT_ID`, y se renderiza `<GoogleLogin :callback="handleGoogleLogin" />` en [LoginView.vue](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/views/LoginView.vue#L86), que envía `id_google.credential` a `POST /api/auth/google`.

#### `vue3-toastify`
- **Función:** Librería de notificaciones emergentes (*toasts*) no bloqueantes para Vue 3. Permite dar feedback visual inmediato (éxito, error, advertencia, información) con cierre automático y prevención de duplicados mediante `toastId`.
- **Ejemplo en el sistema:** Configurada globalmente en [main.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/main.js#L23-L27) (`autoClose: 3000`, `limit: 4`) y encapsulada en [toast.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/src/utils/toast.js#L1-L79) (`mostrarErrores`, `mostrarError`, `mostrarSuccess`, `mostrarAviso`, `mostrarInfo`), usada en todo el portal.

---

### C. Frontend — Dependencias de desarrollo (`portal/package.json`)

> [!TIP]
> Estas dependencias **no se incluyen en el bundle final de producción** que descarga el navegador; se usan únicamente en tu computadora para compilar, depurar, analizar y formatear el código del portal.

#### `vite`
- **Función:** Herramienta moderna de *build* y servidor de desarrollo basado en ES Modules nativos. Ofrece arranque instantáneo con *Hot Module Replacement* (HMR) en desarrollo, inyección de variables `VITE_*` desde `.env` y empaquetado optimizado (Rollup) para producción.
- **Ejemplo en el sistema:** Configurado en [vite.config.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/vite.config.js#L1-L18) (con el alias `@` apuntando a `./src`) y ejecutado con `npm run dev` y `npm run build` en [package.json](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/package.json#L7-L9).

#### `@vitejs/plugin-vue`
- **Función:** Plugin oficial de Vite que permite compilar archivos *Single File Component* (`.vue`), transformando sus bloques `<template>`, `<script setup>` y `<style scoped>` en JavaScript y CSS estándar del navegador.
- **Ejemplo en el sistema:** Se registra como `vue()` dentro del arreglo `plugins` en [vite.config.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/vite.config.js#L4-L10).

#### `vite-plugin-vue-devtools`
- **Función:** Plugin de desarrollo para Vite que habilita el panel integrado de Vue DevTools en la aplicación mientras corre en modo `dev`, permitiendo inspeccionar el árbol de componentes, el estado de Pinia y las rutas activas.
- **Ejemplo en el sistema:** Se registra como `vueDevTools()` en [vite.config.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/vite.config.js#L5-L11).

#### `eslint`
- **Función:** Analizador estático (*linter*) de código JavaScript y Vue que detecta errores de sintaxis, variables no usadas, errores lógicos y violaciones de reglas antes de ejecutar la aplicación.
- **Ejemplo en el sistema:** Configurado en [eslint.config.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/eslint.config.js#L1-L30) y ejecutado mediante el script `"lint:eslint": "eslint . --fix --cache"` en [package.json](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/package.json#L12).

#### `@eslint/js`
- **Función:** Paquete oficial que provee el conjunto base de reglas recomendadas de ESLint para JavaScript puro (`recommended`).
- **Ejemplo en el sistema:** Se importa como `js` y se aplica `js.configs.recommended` en [eslint.config.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/eslint.config.js#L3-L24).

#### `eslint-plugin-vue`
- **Función:** Plugin oficial de ESLint para Vue.js que agrega reglas específicas para componentes `.vue` (uso válido de directivas como `v-for` con `:key`, `v-if`, estructura de templates, etc.).
- **Ejemplo en el sistema:** Se importa como `pluginVue` y se aplica `...pluginVue.configs['flat/essential']` en [eslint.config.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/eslint.config.js#L4-L25).

#### `vue-eslint-parser`
- **Función:** Parser personalizado para ESLint que sabe leer la sintaxis HTML de la etiqueta `<template>` de los archivos `.vue` además de su `<script>`, requisito indispensable para que `eslint-plugin-vue` pueda analizar plantillas.
- **Ejemplo en el sistema:** Declarado en [package.json](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/package.json#L44) y utilizado internamente por `eslint-plugin-vue` cuando se ejecuta `npm run lint:eslint` sobre los `.vue`.

#### `globals`
- **Función:** Diccionario estándar de identificadores globales según el entorno de ejecución (navegador, Node, etc.), evitando que ESLint marque como "variable no definida" objetos nativos como `window`, `document` o `localStorage`.
- **Ejemplo en el sistema:** En [eslint.config.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/eslint.config.js#L2-L21) se pasa `...globals.browser` dentro de `languageOptions.globals`.

#### `oxlint`
- **Función:** Linter de JavaScript/TypeScript/Vue ultrarrápido escrito en Rust (proyecto Oxc). Se ejecuta antes que ESLint para atrapar errores de corrección en milisegundos.
- **Ejemplo en el sistema:** Configurado en [.oxlintrc.json](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/.oxlintrc.json#L1-L10) (plugins `eslint`, `unicorn`, `oxc`, `vue`, categoría `correctness: "error"`) y ejecutado con `"lint:oxlint": "oxlint . --fix"` en [package.json](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/package.json#L11).

#### `eslint-plugin-oxlint`
- **Función:** Plugin puente que lee la configuración de `oxlint` y apaga en ESLint las reglas equivalentes que ya fueron chequeadas por `oxlint`, acelerando el análisis y evitando reportes duplicados.
- **Ejemplo en el sistema:** Importado en [eslint.config.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/eslint.config.js#L5-L27) mediante `...pluginOxlint.buildFromOxlintConfigFile('.oxlintrc.json')`.

#### `prettier`
- **Función:** Formateador automático de código opinado que unifica estilo (indentación, comillas, puntos y comas, saltos de línea) en todos los archivos del equipo.
- **Ejemplo en el sistema:** Configurado en [.prettierrc.json](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/.prettierrc.json#L1-L6) (`semi: false`, `singleQuote: true`, `printWidth: 100`) y ejecutado con `"format": "prettier --write --experimental-cli src/"` en [package.json](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/package.json#L13).

#### `eslint-config-prettier`
- **Función:** Configuración de ESLint que desactiva todas las reglas puramente estilísticas que podrían entrar en conflicto con el formato aplicado por Prettier.
- **Ejemplo en el sistema:** Se importa como `skipFormatting` y se agrega al final del arreglo de configuración en [eslint.config.js](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/eslint.config.js#L6-L29).

#### `npm-run-all2`
- **Función:** Utilidad CLI multiplataforma que provee los comandos `run-s` (secuencial) y `run-p` (paralelo) para orquestar múltiples scripts de `package.json` mediante comodines.
- **Ejemplo en el sistema:** En [package.json](file:///c:/Users/Carlo/Documents/FACULTAD/4to-anio/Proyecto%20de%20Software/code/portal/package.json#L10) define `"lint": "run-s \"lint:*\""`, ejecutando primero `lint:oxlint` y luego `lint:eslint`.
