# Código a Voluntad

Plataforma web que conecta **organizaciones sociales** (colectivos) que necesitan desarrollar tecnología con **personas colaboradoras** que quieren aportar su tiempo y sus habilidades.

Los colectivos publican proyectos con los perfiles que buscan; las personas encuentran proyectos compatibles con sus habilidades, se postulan y, una vez aceptadas, el colectivo accede a sus datos de contacto para empezar a trabajar.

![Node](https://img.shields.io/badge/Node-24-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose%209-47A248?logo=mongodb&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)

---

## Funcionalidades

### Para colectivos
- **Proyectos con perfiles**: alta de un proyecto junto a los perfiles buscados (habilidades requeridas y opcionales, modalidad, dedicación horaria y cupo opcional).
- **Control de la búsqueda**: apertura por proyecto y por perfil, con fecha de vencimiento opcional.
- **Revisión de postulaciones**: aceptar o rechazar respetando el cupo; dar de baja participaciones.
- **Personas compatibles**: búsqueda de quienes cumplen todas las habilidades requeridas de un perfil.
- **Invitaciones**: mensajes internos a una o varias personas, con réplica opcional por email, WhatsApp o SMS.
- **Avance del proyecto**: hitos con porcentaje de concreción y control de edición concurrente.
- **Webhooks**: suscripción a eventos (`postulacion.creada`, `colaboracion.aceptada`, `postulacion.rechazada`, `proyecto.cerrado`) con entregas firmadas y reintentos.
- **Estadísticas** propias del colectivo.

### Para personas colaboradoras
- **Catálogo** con búsqueda por texto, filtros (habilidades, modalidad, búsqueda abierta), orden y paginación.
- **"Compatibles conmigo"**: proyectos con coincidencia total o parcial con sus habilidades.
- **Postulación**, incluso de forma **anónima**; bandeja privada con el historial de estados.
- **Perfil** con habilidades, cuentas de redes y medios de contacto privados.
- **LinkedIn**: conexión OAuth para compartir logros y proyectos.

### Generales
- Registro e inicio de sesión con roles, recuperación de contraseña por email.
- Directorio público de la comunidad y estadísticas globales.
- Documentación interactiva de la API con Swagger.

## Stack

| Capa | Tecnologías |
| --- | --- |
| Backend | Node.js 24, Express 5 (ES modules), Mongoose 9, Zod 4, JWT, bcryptjs, Nodemailer |
| Documentación API | OpenAPI generado desde los schemas Zod (`zod-to-openapi`) + Swagger UI |
| Frontend | React 19, React Router 6, Axios, Create React App, sonner |
| Base de datos | MongoDB |
| Integraciones | Brevo / Gmail (email), Twilio (SMS y WhatsApp), LinkedIn API, webhooks HTTPS |
| Testing | Jest, Testing Library |
| Infraestructura | Docker, Docker Compose, GitHub Actions |

## Arquitectura

Monorepo con npm workspaces:

```
packages/
├── backend/    API REST (Express + MongoDB)
└── frontend/   SPA (React)
```

El backend sigue una arquitectura en capas con el dominio aislado de los frameworks:

```mermaid
flowchart LR
    UI[React SPA] -->|HTTP + cookie| R[Routes y guards]
    R --> C[Controllers<br/>validación Zod]
    C --> S[Services<br/>casos de uso]
    S --> D[Dominio<br/>reglas de negocio]
    S --> P[Repositories]
    P --> M[(MongoDB)]
    C --> DTO[DTOs por destinatario]
    S --> I[Integraciones<br/>email · Twilio · webhooks · LinkedIn]
```

Decisiones de diseño principales:

- **Dominio puro**: las entidades (`Proyecto`, `Perfil`, `Postulacion`, …) concentran las reglas de negocio y no dependen de Express, Zod ni Mongoose.
- **Inyección de dependencias por constructor**: `app.js` compone repositorios, servicios y adaptadores, lo que facilita testear cada capa de forma aislada.
- **DTOs por destinatario**: la misma postulación se proyecta distinto para el público, para la propia persona y para el colectivo. Los datos de contacto solo se comparten con una postulación aceptada.
- **Agregados en MongoDB**: perfiles e hitos embebidos en el proyecto; cuentas y medios de contacto embebidos en la persona; postulaciones y notificaciones en colecciones propias.
- **Mismo origen en producción**: una única imagen Docker compila el frontend y Express lo sirve junto a la API, de modo que la cookie de sesión funciona sin CORS entre sitios.
- **Integraciones desacopladas**: los envíos externos se replican después de persistir el mensaje interno; los webhooks se encolan y un worker los entrega con reintentos, sin bloquear la operación de negocio.

## API

Todos los recursos están bajo `/api`. Con el backend en ejecución, la documentación completa está en **`/api-docs`**.

| Recurso | Descripción |
| --- | --- |
| `/auth` | Registro, login, logout, sesión, recuperación y restablecimiento de contraseña |
| `/proyectos` | Catálogo, buscador, compatibles, alta, edición, cierre, perfiles e hitos |
| `/colectivos` | Datos del colectivo, sus proyectos, postulaciones, participantes, notificaciones y webhooks |
| `/colaboradores` | Directorio, buscador, perfil, cuentas, medios de contacto, postulaciones y notificaciones recibidas |
| `/habilidades` | Catálogo de habilidades |
| `/estadisticas` | Métricas globales y por colectivo |
| `/linkedin` | Conexión OAuth y publicaciones |
| `/health` | Estado del servicio |

Los errores siguen un formato común: `{ error, message, timestamp, errores? }`.

## Seguridad

- Contraseñas con **bcrypt**; sesión con **JWT en cookie httpOnly** (`SameSite=Lax`, `Secure` configurable).
- Autorización en el backend por rol, actor y propiedad del recurso (401 / 403).
- CORS restringido a orígenes explícitos.
- Validación estricta de entradas con Zod (se rechazan campos desconocidos).
- Tokens de recuperación de contraseña de un solo uso, guardados como hash y con vencimiento.
- Secretos de webhooks y tokens de LinkedIn **cifrados** en la base; webhooks firmados con **HMAC-SHA256** y destinos limitados a HTTPS en una lista de hosts permitidos.
- El servidor no arranca sin un `JWT_SECRET` de al menos 32 caracteres.

## Puesta en marcha

### Requisitos
- Node.js 24 y npm
- MongoDB (local o mediante Docker)

### Desarrollo local

```bash
npm ci
cp .env.example .env
cp packages/frontend/.env.example packages/frontend/.env.local
```

Completar `.env` (como mínimo `SERVER_PORT=8000` y `JWT_SECRET`). Para generar un secreto:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

Levantar MongoDB, el backend y el frontend:

```bash
npm run db                                          # MongoDB en Docker
DOTENV_CONFIG_PATH=../../.env npm run dev:backend   # API en http://localhost:8000
npm run start:frontend                              # SPA en http://localhost:3000
```

Al arrancar, el backend carga los catálogos básicos (tipos de colectivo, países, provincias y habilidades) si las colecciones están vacías.

### Docker Compose

```bash
docker compose up -d --build
```

Levanta MongoDB (con volumen persistente), el backend y el frontend en modo desarrollo.

### Despliegue

El `Dockerfile` de la raíz genera una imagen única: compila el frontend y lo sirve desde Express junto a la API. Variables mínimas en producción: `MONGO_URI`, `JWT_SECRET`, `COOKIE_SECURE=true` y `ALLOWED_ORIGINS` con la URL pública. Health check: `/api/health`.

### Variables de entorno

| Variable | Uso |
| --- | --- |
| `SERVER_PORT` / `PORT` | Puerto del backend (`PORT` tiene prioridad). Usar `8000`: Docker Compose la necesita y sin ella el backend usa 3000, el mismo puerto del frontend. |
| `MONGO_URI` | Conexión a MongoDB (por defecto `mongodb://localhost:27017/codigo-a-voluntad`). |
| `JWT_SECRET` | Obligatoria, mínimo 32 caracteres. |
| `JWT_EXPIRACION_SEGUNDOS` | Duración de la sesión (por defecto 3600). |
| `COOKIE_SECURE` | `true` cuando se sirve por HTTPS. |
| `ALLOWED_ORIGINS` | Orígenes del frontend separados por coma. |
| `APP_URL` | URL pública usada en los emails de recuperación. |
| `RECUPERACION_ENLACE_EN_CONSOLA` | Solo local: `true` muestra el enlace de recuperación en la consola del backend. Nunca en el deploy. |
| `NOTIFICACIONES_EXTERNAS_HABILITADAS` | Activa la réplica de mensajes por email, SMS y WhatsApp. |
| `EMAIL_PROVEEDOR`, `BREVO_*`, `GMAIL_*` | Proveedor de email. |
| `TWILIO_*` | SMS y WhatsApp. |
| `WEBHOOK_ENCRYPTION_KEY`, `WEBHOOK_ALLOWED_HOSTS` | Webhooks salientes. |
| `LINKEDIN_*` | Integración con LinkedIn. |
| `REACT_APP_API_URL` | URL de la API para el frontend (`packages/frontend/.env.local`). |
| `REACT_APP_PUBLIC_APP_URL` | Opcional: base de los enlaces para compartir proyectos (por defecto, el origen de la página). |

`.env.example` documenta cada variable. Sin las credenciales opcionales, las integraciones correspondientes quedan desactivadas.

## Tests y CI

```bash
npm test --workspace=backend -- --runInBand                       # backend
CI=true npm test --workspace=frontend -- --watchAll=false         # frontend
CI=true npm run build --workspace=frontend                        # build
```

Los tests cubren dominio, servicios, repositorios, endpoints HTTP, middlewares e integraciones del backend, y páginas, componentes, hooks y servicios del frontend. No necesitan una base real ni credenciales externas.

GitHub Actions ejecuta en cada push y pull request los tests del backend y los tests y el build del frontend.

## Limitaciones conocidas y próximos pasos

- Aceptaciones con cupo y bajas múltiples no son transaccionales: ante concurrencia alta podría superarse un cupo.
- La interfaz todavía no expone el cierre de proyectos (disponible en la API).
- Los envíos por email, SMS y WhatsApp no tienen seguimiento de entrega ni reintentos automáticos.
- Reforzar la validación de destinos de webhooks a nivel DNS/IP.

## Licencia

Distribuido bajo licencia MIT. Ver [LICENSE](LICENSE).
