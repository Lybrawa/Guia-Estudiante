# Research: Consulta de Trámites Institucionales

**Fecha**: 2026-12-02 · **Plan**: [plan.md](./plan.md)

Cada decisión indica qué se eligió, por qué y qué se descartó. No quedan puntos "NEEDS CLARIFICATION"
en el contexto técnico.

## 1. Hosting con base de datos integrada

- **Decision**: El hosting SSD con cPanel que ya tiene contratado el IES. Según la revisión del
  2026-12-02 ofrece: "Setup Node.js App" (versiones 10 a 24, gestionadas con Phusion Passenger),
  bases de datos PostgreSQL creables desde el panel, y Terminal/SSH funcional. La app corre como
  aplicación Node.js de cPanel con **Node.js 24.22.3** y la base es **PostgreSQL 13.23** del mismo
  hosting (versiones confirmadas el 2026-12-02).
- **Rationale**: Cumple la restricción de hosting pagado con BD integrada sin costo adicional; el IES
  ya lo administra desde cPanel (principio II); permite el stack del plan sin cambios.
- **Despliegue**:
  - Next.js se compila en modo `standalone` (genera un `server.js` autocontenido), que es el archivo
    de inicio que Passenger ejecuta.
  - Por SSH: `git pull`, `pnpm install --frozen-lockfile`, `pnpm build`, `pnpm datos:cargar` cuando
    cambien los datos, y reinicio con `touch tmp/restart.txt` (o el botón "Restart" del panel).
  - pnpm se instala en la cuenta con `corepack enable pnpm` (incluido en Node 22/24) o con el
    instalador oficial de pnpm; nunca con npm.
  - Variables de entorno (`DATABASE_URI`, `PAYLOAD_SECRET`, `SESION_SECRET`) en la pantalla de la
    aplicación Node.js de cPanel, no en archivos del repositorio.
  - HTTPS con el certificado AutoSSL de cPanel; respaldos con la herramienta de copias del panel
    (incluyendo la base PostgreSQL).
- **Riesgos a comprobar en una prueba de despliegue al inicio de la implementación**:
  - **Memoria**: el panel no muestra límite de RAM, pero estos hostings suelen tener límites por
    cuenta (ver "Uso de recursos" / "Resource Usage" en cPanel). Si `pnpm build` falla por memoria en el
    servidor, se compila en GitHub Actions y se sube el resultado por SSH.
  - **Versión de PostgreSQL**: confirmada 13.23 (2026-12-02). Es compatible con Payload, pero la
    versión 13 dejó de recibir actualizaciones de seguridad de la comunidad PostgreSQL en noviembre de
    2025. El riesgo es bajo porque la base solo acepta conexiones locales del hosting; se pedirá al
    proveedor si ofrece una versión más reciente y el código no usará funciones exclusivas de versiones
    nuevas, para poder migrar con un respaldo y restauración.
  - **pnpm + Passenger**: comprobar que la salida `standalone` resuelve bien las dependencias
    enlazadas de pnpm. Se valida con una "prueba de humo": desplegar la app mínima (una página y una
    consulta a PostgreSQL) antes de construir la funcionalidad. Si falla, se usa la opción
    `node-linker=hoisted` de pnpm, que instala las dependencias sin enlaces.
  - **Arranque en frío**: Passenger puede detener la app sin visitas; según lo observado en el hosting,
    las aplicaciones casi siempre cargan bien, así que se considera un riesgo menor.
- **Alternatives considered**:
  - Railway o Render (app + PostgreSQL gestionado): más simples de desplegar, pero suponen un pago
    nuevo; quedan como plan B si la prueba de despliegue en cPanel falla.
  - Cambiar a PHP (Laravel + Filament) para encajar en el hosting: innecesario, porque el cPanel sí
    ejecuta Node.js y tiene PostgreSQL.
- **Pendiente operativo (no bloquea)**: confirmar quién del IES administra la cuenta de cPanel y el
  dominio, y que el plan incluya respaldos de bases de datos.

## 2. Framework y gestión de contenido

- **Decision**: Next.js (App Router) con Payload CMS 3 integrado y el adaptador de PostgreSQL.
- **Rationale**: Payload 3 se instala dentro de la app Next.js: un proyecto, un despliegue, una base.
  Define colecciones tipadas (trámites, rutas…) y trae panel de administración con roles, que la
  funcionalidad futura de administración solo tendrá que configurar (principio III). Next.js renderiza
  las fichas en el servidor (rápidas en 3G) y permite revalidarlas cuando cambia el contenido.
- **Alternatives considered**: Next.js + Prisma sin CMS (habría que construir el panel); Strapi
  (servicio aparte); Astro estático + Markdown (editar exige Git, viola el principio III); Laravel +
  Filament (buena opción, pero el proyecto ya se definió en Node/pnpm).

## 3. Búsqueda por nombre y por ruta

- **Decision**: Búsqueda en el navegador con Fuse.js sobre un índice ligero (nombre, proceso, rutas,
  costo, plazo de cada trámite y nombre/meta de cada ruta) que el servidor entrega con la página de
  inicio. Antes de comparar, texto y consulta se normalizan: minúsculas, sin tildes ni diéresis
  (`NFD` + eliminar marcas). Umbral de similitud ajustado para tolerar 1–2 letras de error (FR-009).
- **Rationale**: Con ~31 trámites y 4 rutas el índice pesa pocos KB; filtrar en el cliente es
  instantáneo aun en 3G (SC-004) y no requiere extensiones de base ni servicio de búsqueda.
- **Alternatives considered**: PostgreSQL `unaccent` + `pg_trgm` (exige extensiones y una llamada por
  tecla); Meilisearch/Algolia (servicio adicional, sobredimensionado).

## 4. Extracción del contenido del MPA

- **Decision**: Transcripción asistida página por página del PDF escaneado (lectura de las imágenes y
  dictado estructurado) a archivos JSON en `datos/mpa/`, uno por proceso, más `rutas.json`. Cada
  trámite guarda `paginaMpa`. Un esquema Zod (espejo de `contracts/datos-mpa.schema.json`) valida los
  archivos en `pnpm test`. Los datos dudosos se marcan `estado: "pendiente-revision"` y no se publican.
  `pnpm datos:cargar` hace upsert en la base por `slug`.
- **Rationale**: El PDF no tiene texto (es imagen); un OCR automático confunde tablas y montos. Revisar
  cada trámite contra su página asegura SC-001. JSON en Git deja historial y permite revisión.
- **Alternatives considered**: OCR automático (Tesseract) sin revisión: errores en montos y viñetas;
  digitar directo en el panel: sin validación ni historial.
- **Notas**: el PDF (`MANUAL-DE-PROCESOS-MPA.pdf`) está en `.gitignore`; solo se versiona la
  transcripción. El monto en soles es el oficial; el % de UIT se guarda con su año (2025) como
  referencia (clarificación 4).

## 5. Inicio de sesión de estudiantes

- **Decision**: Módulo propio. `POST /api/estudiantes/sesion` recibe código y DNI, busca el registro en
  `EstudiantesHabilitados`, verifica el DNI con argon2id y crea/actualiza la `Cuenta`. La sesión es un
  identificador aleatorio de 256 bits guardado como hash en la tabla de sesiones y enviado en cookie
  `httpOnly`, `Secure`, `SameSite=Lax`, con vigencia de 30 días renovable.
- **Rationale**: Cumple FR-027 sin correo ni contraseña; sesiones revocables al borrar la cuenta
  (FR-025, FR-031).
- **Alternatives considered**: Auth.js con proveedor de credenciales (añade abstracción sin beneficio
  aquí); JWT sin estado (no se puede revocar al borrar la cuenta).

## 6. Protección del documento de identidad (DNI o carné de extranjería)

- **Decision**: argon2id (`@node-rs/argon2`) con parámetros recomendados por OWASP; el DNI nunca se
  guarda en claro, ni se muestra, ni se registra en logs. El CSV de origen se procesa en memoria.
- **Rationale**: FR-029 y principio IV. Aplica igual al carné de extranjería (FR-027). Un DNI tiene solo 8 dígitos, así que el hash lento más el
  bloqueo por intentos (punto 7) son las defensas reales.
- **Alternatives considered**: bcrypt (aceptable; argon2id es la recomendación actual); cifrado
  reversible (innecesario: nunca se necesita leer el DNI).

## 7. Bloqueo por intentos fallidos

- **Decision**: Tabla `IntentosIngreso` por código (normalizado). Al 5.º fallo en 15 minutos se bloquea
  ese código 15 minutos. El mensaje es el mismo para código inexistente, DNI incorrecto o bloqueo
  ("No pudimos verificar tus datos"), salvo que el bloqueo indica cuándo reintentar sin confirmar que
  el código existe. Además, límite general por IP (30 intentos/15 min) para frenar barridos de códigos.
- **Rationale**: FR-030; funciona aunque la app corra en varias instancias porque vive en la base.
- **Alternatives considered**: límite en memoria (se pierde al reiniciar o escalar).

## 8. Importación de la lista oficial

- **Decision**: `pnpm estudiantes:importar <archivo.csv>` (formato en `contracts/lista-estudiantes.md`).
  Valida todo el archivo antes de tocar la base; calcula altas, cambios y bajas; si las bajas superan
  el 20 % de los habilitados actuales, aborta sin cambios (salvo `--confirmar-bajas`). En una sola
  transacción aplica altas/cambios y borra definitivamente a quienes salen, con su cuenta, avance y
  sesiones (FR-031). Muestra un resumen con conteos, sin datos personales.
- **Rationale**: FR-028 y FR-031; la salvaguarda evita borrados masivos por un archivo incompleto.
- **Alternatives considered**: subir la lista desde el panel (pertenece a la funcionalidad de
  administración futura).

## 9. Actualización del contenido sin redesplegar

- **Decision**: Las páginas de ficha y ruta se generan en el servidor y se guardan en caché; un hook
  `afterChange` de Payload revalida las rutas afectadas (`/tramites/[slug]`, `/rutas/[slug]`, inicio).
  `pnpm datos:cargar` dispara la misma revalidación.
- **Rationale**: Principio III y FR-021: los cambios se ven sin redesplegar, y la futura edición desde
  el panel funcionará sin cambios en esta funcionalidad.

## 10. Totales y avance de una ruta

- **Decision**: Costo total = suma de los montos en soles de las etapas obligatorias más las de la
  variante elegida; las condicionales se muestran aparte ("+ S/ X si corresponde"). Plazo total = suma
  de plazos en días hábiles, presentado como "aprox.". El avance se guarda por trámite (no por ruta),
  así marcar un trámite se refleja en todas las rutas que lo incluyen (FR-024).
- **Alternatives considered**: guardar avance por etapa de ruta (duplicaría marcas entre rutas).

## 11. Pruebas y accesibilidad

- **Decision**: Vitest para unitarias e integración (con un PostgreSQL de prueba local o una base de
  prueba separada creada en el cPanel); Playwright con viewport 360×800 para e2e; `@axe-core/playwright` con reglas
  `wcag2a`, `wcag2aa`, `wcag21aa` en cada pantalla. Lighthouse manual antes de cada entrega.
- **Rationale**: Principios I y V; un solo comando (`pnpm test` / `pnpm test:e2e`) para el equipo.

## 12. Registro y monitoreo (punto pendiente de bajo impacto del clarify)

- **Decision**: Solo logs del servidor del hosting, sin código ni DNI. En esta funcionalidad no se
  registran búsquedas ni búsquedas sin resultados.
- **Rationale**: Mantiene la funcionalidad simple y sin nuevos datos personales; se puede añadir
  medición anónima más adelante si el IES la pide.
