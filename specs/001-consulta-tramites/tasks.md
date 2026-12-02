---

description: "Lista de tareas para implementar la consulta de trámites institucionales"
---

# Tasks: Consulta de Trámites Institucionales

**Input**: Documentos de diseño en `specs/001-consulta-tramites/`

**Prerequisites**: [plan.md](./plan.md), [spec.md](./spec.md), [research.md](./research.md),
[data-model.md](./data-model.md), [contracts/](./contracts/), [quickstart.md](./quickstart.md)

**Tests**: Se incluyen porque el principio V de la constitución exige pruebas automatizadas en las
funcionalidades críticas (inicio de sesión, datos personales, búsqueda, fidelidad del contenido) y una
prueba e2e por flujo principal con revisión axe (principio I).

**Organization**: Tareas agrupadas por historia de usuario para implementarlas y probarlas por separado.

**Reglas para todas las tareas**:

- Solo **pnpm**: `pnpm add`, `pnpm add -D`, `pnpm <script>`, `pnpm dlx`. Prohibido npm, yarn y npx.
- Comentarios, mensajes de interfaz y documentación en **español**.
- Interfaz mobile-first desde 360 px, objetivos táctiles ≥ 44 px, íconos siempre con etiqueta visible o
  `aria-label`, animaciones ≤ 300 ms desactivadas con `prefers-reduced-motion` (principios I y VII).
- Nunca registrar en logs ni mostrar el documento de identidad (DNI o carné de extranjería) ni el código de estudiante (principio IV).
- `paginaMpa` es el número de página **del archivo PDF** (1–102), no el número impreso en la hoja
  (el impreso es uno menos). El PDF está en la raíz como `MANUAL-DE-PROCESOS-MPA.pdf` y está en
  `.gitignore`: no se sube.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Se puede hacer en paralelo (archivos distintos, sin dependencias pendientes)
- **[Story]**: Historia de usuario a la que pertenece (US1, US2, US3)

---

## Phase 1: Setup (infraestructura compartida)

**Purpose**: Crear el proyecto y comprobar que se puede desplegar en el cPanel del IES antes de
construir la funcionalidad.

- [ ] T001 Crear la app Next.js + Payload CMS 3 con adaptador PostgreSQL en la raíz del repositorio con `pnpm dlx create-payload-app` (plantilla en blanco, base `postgres`, gestor pnpm), conservando en `package.json` los campos `name`, `private`, `packageManager` y fijando `"engines": { "node": ">=24", "pnpm": ">=12" }`; reemplazar el script `preinstall` por `pnpm dlx only-allow pnpm`
- [ ] T002 [P] Activar TypeScript estricto en `tsconfig.json` y configurar ESLint + Prettier con scripts `pnpm lint` y `pnpm format` en `package.json`
- [ ] T003 [P] Configurar Tailwind CSS en `src/app/(guia)/globals.css` y `tailwind.config.ts`: diseño desde 360 px, paleta con contraste ≥ 4.5:1, foco visible en todos los elementos interactivos y regla global `@media (prefers-reduced-motion: reduce)` que anula transiciones y animaciones
- [ ] T004 [P] Crear `.env.example` con `DATABASE_URI`, `PAYLOAD_SECRET`, `SESION_SECRET` e `IP_HASH_SAL` (sin valores reales) y añadir a `.gitignore`: `.env`, `.env.local`, `*.csv` y la excepción `!tests/fixtures/*.csv`
- [ ] T005 [P] Configurar Vitest en `vitest.config.ts` con scripts `pnpm test` (unit + integration) y una base PostgreSQL de prueba leída de `DATABASE_URI_TEST`
- [ ] T006 [P] Configurar Playwright en `playwright.config.ts` (viewport 360×800, `locale: "es-PE"`) con script `pnpm test:e2e`, y crear el helper `tests/e2e/axe.ts` que ejecuta `@axe-core/playwright` con las etiquetas `wcag2a`, `wcag2aa`, `wcag21aa` y falla si hay violaciones
- [ ] T007 Configurar `output: "standalone"` en `next.config.ts` y crear `src/app/api/salud/route.ts` que responde `{ "ok": true, "postgres": "<versión>" }` consultando `SELECT version()` (prueba de humo)
- [ ] T008 Desplegar la prueba de humo en el cPanel del IES (aplicación Node.js 24.22.3, PostgreSQL 13.23) por SSH: `pnpm install --frozen-lockfile`, `pnpm build`, archivo de inicio `.next/standalone/server.js`, reinicio con `touch tmp/restart.txt`; verificar que `/api/salud` responde; si aparece "Cannot find module", añadir `node-linker=hoisted` a `.npmrc` y repetir; si el build falla por memoria, compilar en GitHub Actions y subir `.next/standalone`; registrar los pasos que funcionaron en `docs/despliegue.md`

**Checkpoint**: El proyecto compila, las pruebas corren vacías y la app mínima responde en el hosting real.

---

## Phase 2: Foundational (requisitos que bloquean todas las historias)

**Purpose**: Modelo de contenido, carga de datos del MPA, transcripción completa y utilidades comunes.

**⚠️ CRITICAL**: Ninguna historia puede empezar hasta completar esta fase.

### Modelo de contenido y carga de datos

- [ ] T009 Crear los esquemas Zod en `src/lib/datos/esquema-mpa.ts` equivalentes a `specs/001-consulta-tramites/contracts/datos-mpa.schema.json` (archivo de proceso y archivo de rutas), exportando los tipos `ArchivoProceso`, `TramiteMpa`, `ArchivoRutas`, `RutaMpa`
- [ ] T010 [P] Escribir pruebas en `tests/unit/esquema-mpa.test.ts`: acepta un trámite válido; rechaza `descripcion` de más de 200 caracteres, `costo.tipo = "monto"` sin `soles`, `porcentajeUit` sin `anioUit`, `paginaMpa` fuera de 1–102, `requisitos` o `pasos` vacíos, etapa `condicional` sin `condicion` y `grupoVariante` sin `etiquetaVariante`
- [ ] T011 [P] Crear la colección `src/collections/Procesos.ts`: `numero` entero "1–16, único", `nombre` "obligatorio, único", `slug` "único, derivado del nombre"
- [ ] T012 [P] Crear la colección `src/collections/Oficinas.ts`: `nombre` "obligatorio, único; solo el nombre (sin ubicación ni horario)", `slug` único
- [ ] T013 Crear la colección `src/collections/Tramites.ts` según `data-model.md`: `nombre`, `slug` "único, estable", `proceso` (relación obligatoria), `subproceso`, `descripcion` "obligatoria, máx. ~200 caracteres", `textoManual` "opcional; párrafo original completo del MPA, mostrado plegado", `costoSoles` decimal "≥ 0; null solo si costoTipo ≠ monto", `costoTipo` enum `monto | gratuito | consultar-caja`, `porcentajeUit`, `anioUit` "obligatorio si hay porcentajeUit", `notasPago`, `plazoDias`, `plazoTexto` obligatorio, `oficinaInicio` (relación obligatoria), `requisitos` array "≥ 1" de `{ orden, texto, condicional }`, `pasos` array "≥ 1" de `{ numero, responsables[] → Oficinas, descripcion, decision? }`, `paginaMpa` "1–102", `estado` enum `borrador | pendiente-revision | publicado | despublicado`; lectura pública solo de `publicado`
- [ ] T014 Registrar las colecciones y una colección mínima `src/collections/Usuarios.ts` (usuarios del panel, sin datos de estudiantes) en `src/payload.config.ts` con `@payloadcms/db-postgres`, sin usar funciones exclusivas de PostgreSQL > 13
- [ ] T015 [P] Crear el hook `src/collections/hooks/revalidar.ts` (`afterChange` y `afterDelete`) que llama a `revalidatePath` de `/`, `/tramites/{slug}` y `/rutas` y `/rutas/{slug}` afectadas; conectarlo en `Tramites.ts`
- [ ] T016 Crear `scripts/validar-mpa.ts` y el script `pnpm datos:validar`: valida cada archivo de `datos/mpa/procesos/*.json` y `datos/mpa/rutas.json` con los esquemas de T009, comprueba slugs únicos, que cada `oficinaInicio` y responsable exista en `datos/mpa/oficinas.json` y que cada etapa de ruta apunte a un trámite existente; imprime conteo por `estado`
- [ ] T017 Crear `scripts/cargar-mpa.ts` y el script `pnpm datos:cargar`: ejecuta la validación de T016, hace upsert por `slug` de oficinas, procesos y trámites con la API local de Payload y revalida las páginas afectadas
- [ ] T018 [P] Escribir la prueba de integración `tests/integration/cargar-mpa.test.ts`: cargar dos veces no duplica registros; cambiar `costo.soles` en el JSON y recargar actualiza el trámite; un trámite `pendiente-revision` no aparece en las consultas públicas

### Utilidades y diseño comunes

- [ ] T019 [P] Crear `src/lib/busqueda/normalizar.ts` (minúsculas, `normalize("NFD")` y eliminación de marcas diacríticas, espacios colapsados) y su prueba `tests/unit/normalizar.test.ts` ("CONVALIDACIÓN" → "convalidacion", "Güe" → "gue")
- [ ] T020 [P] Crear `src/lib/formato.ts` y su prueba `tests/unit/formato.test.ts`: costo `S/ 1 550.00`; referencia `28.182 % UIT 2025`; `gratuito` → "Gratuito"; `consultar-caja` → "Consultar en Caja"; fecha `Actualizado el 2 dic. 2026` (es-PE)
- [ ] T021 [P] Crear el layout público `src/app/(guia)/layout.tsx`: `<html lang="es">`, enlace "Saltar al contenido", encabezado con el nombre de la guía y enlace a Rutas, `<main id="contenido">`
- [ ] T022 [P] Crear los componentes base accesibles: `src/componentes/DatoClave.tsx` (ícono + etiqueta + valor), `src/componentes/Acordeon.tsx` (`<details>/<summary>` con transición ≤ 300 ms), `src/componentes/Cargando.tsx` y `src/componentes/AvisoVacio.tsx` (mensaje de 1 línea + enlace)

### Transcripción del MPA (fuente: `MANUAL-DE-PROCESOS-MPA.pdf`, sección V)

Cada archivo sigue `contracts/datos-mpa.schema.json`. Por cada trámite: copiar requisitos, costo, plazo y
pasos tal como el manual; `descripcion` de máx. 200 caracteres resumiendo el párrafo introductorio y `textoManual` con ese párrafo completo y literal; requisitos, costo, plazo, responsables y pasos se copian literalmente, sin resumir;
`oficinaInicio` = oficina del primer paso que hace el estudiante (si el paso dice "Estudiante / Mesa de partes", es Mesa de partes; si no hay ninguna, "Secretaría Académica"); costo en soles como oficial y `porcentajeUit` + `anioUit: 2025` como referencia; cualquier
dato ilegible o ambiguo → `estado: "pendiente-revision"` con nota en `docs/pendientes-mpa.md`; el resto
→ `estado: "publicado"`. Cada variante con requisitos o costo propios es un trámite aparte.

- [ ] T023 Crear `datos/mpa/oficinas.json` con todas las oficinas y cargos que aparecen como responsables en los procedimientos del MPA (Mesa de partes, Caja, Secretaría Académica, Jefe de Unidad Administrativa, Jefe de Unidad Académica, Coordinador de área académica, Dirección General, Comisión de admisión, Comité de titulación, MINEDU y los demás que se encuentren)
- [ ] T024 [P] Transcribir el proceso 1 "Admisión" (a ordinaria, b exoneración: A deportistas calificados y estudiantes talentosos, B servicio militar voluntario; c ingreso extraordinario; d centro de preparación académica; desde la pág. 6 del PDF) en `datos/mpa/procesos/01-admision.json`
- [ ] T025 [P] Transcribir el proceso 2 "Matrícula" (a ingresantes, b ratificación, c extemporánea) en `datos/mpa/procesos/02-matricula.json`
- [ ] T026 [P] Transcribir el proceso 3 "Reserva de matrícula" en `datos/mpa/procesos/03-reserva-de-matricula.json`
- [ ] T027 [P] Transcribir el proceso 4 "Licencia de estudios" en `datos/mpa/procesos/04-licencia-de-estudios.json`
- [ ] T028 [P] Transcribir el proceso 5 "Reincorporación" en `datos/mpa/procesos/05-reincorporacion.json`
- [ ] T029 [P] Transcribir el proceso 6 "Convalidación" (a entre planes de estudios, b por unidades de competencia) en `datos/mpa/procesos/06-convalidacion.json`
- [ ] T030 [P] Transcribir el proceso 7 "Traslados" (a interno, b externo) en `datos/mpa/procesos/07-traslados.json`
- [ ] T031 [P] Transcribir el proceso 8 "Obtención de certificados y/o constancias" (a ingreso, b egreso, c no adeudar, d estudios — pág. 61, e certificado de estudios — pág. 63, f certificado modular — pág. 65) en `datos/mpa/procesos/08-certificados-y-constancias.json`
- [ ] T032 [P] Transcribir el proceso 9 "Grado de bachiller técnico" (pág. 67–69) en `datos/mpa/procesos/09-bachiller-tecnico.json`
- [ ] T033 [P] Transcribir el proceso 10 "Título profesional técnico" (a trabajo de aplicación profesional — pág. 70–73, b examen de suficiencia profesional — pág. 74–76) en `datos/mpa/procesos/10-titulo-profesional-tecnico.json`
- [ ] T034 [P] Transcribir el proceso 11 "Duplicados" (pág. 77–78) en `datos/mpa/procesos/11-duplicados.json`
- [ ] T035 [P] Transcribir el proceso 12 "Rectificaciones" en `datos/mpa/procesos/12-rectificaciones.json`
- [ ] T036 [P] Transcribir el proceso 13 "Programas de formación continua" en `datos/mpa/procesos/13-formacion-continua.json`
- [ ] T037 [P] Transcribir el proceso 14 "Experiencias formativas en situaciones reales de trabajo" (EFSRT) en `datos/mpa/procesos/14-experiencias-formativas.json`
- [ ] T038 [P] Transcribir el proceso 15 "Otorgamiento de becas y/o estímulos" en `datos/mpa/procesos/15-becas-y-estimulos.json`
- [ ] T039 [P] Transcribir el proceso 16 "Evaluación de aprendizajes" (a ordinaria, b por recuperación, c extraordinaria) en `datos/mpa/procesos/16-evaluacion-de-aprendizajes.json`
- [ ] T040 Ejecutar `pnpm datos:validar` y `pnpm datos:cargar`, corregir errores y revisar contra el PDF 5 trámites al azar campo por campo (costo, plazo, requisitos, pasos); anotar el resultado en `docs/pendientes-mpa.md`

**Checkpoint**: La base tiene todos los trámites del MPA y las utilidades comunes están probadas.

---

## Phase 3: User Story 1 - Buscar un trámite por nombre (Priority: P1) 🎯 MVP

**Goal**: El estudiante escribe parte del nombre y ve al instante los trámites que coinciden, sin
importar tildes, mayúsculas ni errores leves.

**Independent Test**: Con los trámites cargados, escribir "constancia", "CONVALIDACION" y "constansia"
en el inicio y comprobar resultados; escribir "xyz123" y ver el estado vacío (quickstart escenarios 1–3).

### Tests for User Story 1

> Escribirlas primero y comprobar que fallan antes de implementar.

- [ ] T041 [P] [US1] Prueba unitaria `tests/unit/busqueda.test.ts` con un índice de ejemplo: "constancia" devuelve las 4 constancias; "CONVALIDACION" = "convalidación"; "constansia" (1 letra de error) encuentra constancias; "xyz123" devuelve lista vacía
- [ ] T042 [P] [US1] Prueba e2e `tests/e2e/busqueda.spec.ts`: buscar en `/`, abrir un resultado, ver el estado "sin resultados" con enlace a procesos y pasar la revisión axe de `tests/e2e/axe.ts`

### Implementation for User Story 1

- [ ] T043 [P] [US1] Crear `src/lib/busqueda/indice.ts`: construye en el servidor el índice ligero de trámites `publicado` (slug, nombre normalizado y original, proceso, costo formateado, plazoTexto) con la API local de Payload
- [ ] T044 [P] [US1] Crear `src/lib/busqueda/buscar.ts`: configura Fuse.js sobre el índice normalizado (claves `nombre` con mayor peso y `proceso`), con umbral que tolere 1–2 letras de error (FR-009), y exporta `buscar(indice, texto)`
- [ ] T045 [US1] Crear el componente cliente `src/componentes/Buscador.tsx`: campo con etiqueta visible, resultados que se actualizan mientras se escribe (espera de 150 ms), texto sincronizado con `?q=` en la URL, lista con `aria-live="polite"` y estado vacío con `AvisoVacio` (depende de T043, T044)
- [ ] T046 [P] [US1] Crear `src/componentes/TarjetaTramite.tsx`: nombre, proceso, costo y plazo (FR-008) como enlace táctil completo de ≥ 44 px a `/tramites/{slug}`
- [ ] T047 [P] [US1] Crear `src/componentes/ListaProcesos.tsx`: trámites agrupados por proceso en acordeones, ordenados por `numero` (FR-010)
- [ ] T048 [US1] Implementar la página de inicio `src/app/(guia)/page.tsx`: buscador como acción principal, debajo la lista por procesos; el índice se entrega con la página para buscar en el cliente

**Checkpoint**: La búsqueda por nombre funciona sola y pasa sus pruebas.

---

## Phase 4: User Story 2 - Consultar la ficha completa de un trámite (Priority: P1)

**Goal**: El estudiante ve de un vistazo costo, plazo, oficina y responsables, y debajo los requisitos y
los pasos.

**Independent Test**: Abrir `/tramites/admision-ordinaria` y verificar S/ 300.00, 5.456 % UIT 2025,
01 día hábil, 6 requisitos y pasos en orden; comparar 5 fichas con su página del PDF (quickstart 4–5).

### Tests for User Story 2

- [ ] T049 [P] [US2] Prueba e2e `tests/e2e/ficha.spec.ts`: la ficha de "Admisión ordinaria" muestra los valores esperados del MPA; las notas de pago empiezan plegadas; un slug inexistente devuelve 404 con aviso y enlace al buscador; revisión axe sin errores

### Implementation for User Story 2

- [ ] T050 [P] [US2] Crear `src/componentes/ListaRequisitos.tsx`: viñetas, requisitos condicionales con la marca "En caso corresponda"
- [ ] T051 [P] [US2] Crear `src/componentes/SecuenciaPasos.tsx`: lista ordenada numerada con responsables y descripción breve; los pasos con `decision` muestran la consecuencia de no cumplir
- [ ] T052 [US2] Implementar `src/app/(guia)/tramites/[slug]/page.tsx`: vista inicial con `DatoClave` para costo (soles + referencia UIT), plazo, oficina de inicio y responsables (FR-012); requisitos y pasos (FR-013); notas de pago y "Texto del manual" (`textoManual`) en `Acordeon`; fecha de actualización (FR-020); `generateMetadata` con título y descripción para compartir (FR-011); páginas en caché revalidadas por el hook de T015
- [ ] T053 [P] [US2] Crear `src/app/(guia)/tramites/[slug]/not-found.tsx`: aviso de 1 línea "Este trámite ya no está vigente" y acceso al buscador, con HTTP 404

**Checkpoint**: Búsqueda y ficha funcionan juntas y por separado.

---

## Phase 5: User Story 3 - Seguir una ruta de trámites hacia una meta (Priority: P2)

**Goal**: El estudiante ve rutas aprobadas como "Quiero titularme" con sus trámites en orden, totales y
variantes, y con su código y documento (DNI o carné de extranjería) marca su avance, guardado en el servidor.

**Independent Test**: Abrir `/rutas/quiero-titularme`, elegir variante y ver totales; ingresar con un
estudiante de prueba, marcar un trámite y ver el avance desde otro navegador; probar bloqueo, borrado
de cuenta e importación de lista (quickstart 6–13).

### Tests for User Story 3

- [ ] T054 [P] [US3] Prueba unitaria `tests/unit/totales-ruta.test.ts`: costo total = obligatorias + variante elegida; sin variante elegida se usa la de menor costo rotulada "desde"; condicionales aparte; plazo total = suma de `plazoDias`; un trámite `consultar-caja` marca "+ montos por confirmar"; avance = realizados / total de la variante elegida
- [ ] T055 [P] [US3] Prueba de integración `tests/integration/sesion.test.ts`: ingreso válido crea la cuenta y la cookie `httpOnly`; código inexistente y documento incorrecto dan el mismo 401 `NO_VERIFICADO`; acepta DNI de 8 dígitos y carné de extranjería de 9–12 letras y números, y rechaza otros formatos con 400; 31 intentos en 15 min desde la misma IP dan 429; al 5.º fallo en 15 min el código queda bloqueado (429 `BLOQUEADO` con `reintentarEn`); un ingreso válido reinicia el contador; ninguna respuesta contiene el documento; la cookie dura 30 días desde el último uso (FR-033)
- [ ] T056 [P] [US3] Prueba de integración `tests/integration/avance.test.ts`: marcar un trámite se refleja en otra ruta que lo incluye (FR-024); elegir variante inválida da 422; `DELETE /avance` borra marcas y conserva la cuenta; `DELETE /cuenta` borra cuenta, sesiones y avance; sin sesión responde 401
- [ ] T057 [P] [US3] Prueba de integración `tests/integration/importar-estudiantes.test.ts`: archivo con una fila inválida no cambia nada; bajas > 20 % abortan sin cambios; con `--confirmar-bajas` se aplican; una baja borra su cuenta, sesiones y avance (FR-031); la salida solo muestra conteos
- [ ] T058 [P] [US3] Prueba e2e `tests/e2e/rutas.spec.ts`: ver la ruta sin sesión, cambiar variante, tocar una casilla y ser llevado a `/ingresar?volver=…`, ingresar con el estudiante ficticio, marcar avance, recargar y ver el avance; revisión axe en `/rutas`, `/rutas/quiero-titularme`, `/ingresar` y `/mi-cuenta`

### Implementation for User Story 3 — consulta de rutas

- [ ] T059 [US3] Crear la colección `src/collections/Rutas.ts` según `data-model.md`: `nombre` "obligatorio, único", `slug`, `meta` "obligatoria, 1 línea", `descripcion` "máx. 2 líneas", `etapas` array "≥ 2" de `{ orden, tramite (relación), tipo obligatoria|condicional, condicion "obligatorio si tipo = condicional", grupoVariante, etiquetaVariante "obligatorio si hay grupoVariante" }`, `aprobada` "debe ser true para publicarse", `estado` `borrador | publicado | despublicado`; validar órdenes consecutivos y "cada grupo de variante tiene ≥ 2 opciones"; conectar el hook de T015; registrarla en `src/payload.config.ts`
- [ ] T060 [US3] Crear `datos/mpa/rutas.json` con las 4 rutas aprobadas: "Quiero ingresar al IES" (admisión ordinaria | exoneración | ingreso extraordinario como variantes → matrícula de ingresantes); "Quiero titularme" (EFSRT → certificado de estudios → constancia de no adeudar → grado de bachiller técnico → título por trabajo de aplicación | examen de suficiencia); "Quiero pausar y retomar mis estudios" (reserva de matrícula | licencia de estudios → reincorporación); "Quiero cambiar de programa o de institución" (traslado interno | externo → convalidación), todas con `aprobada: true`; marcar como condicionales los requisitos "en caso corresponda" del MPA
- [ ] T061 [US3] Extender `scripts/validar-mpa.ts` y `scripts/cargar-mpa.ts` para validar y cargar `datos/mpa/rutas.json` (upsert por slug, resolviendo slugs de trámites)
- [ ] T062 [P] [US3] Crear `src/lib/rutas/totales.ts`: totales de costo y plazo, variante por defecto y cálculo de avance según research §10
- [ ] T063 [P] [US3] Crear `src/componentes/VistaRuta.tsx`: secuencia visual numerada de etapas con costo y plazo de cada trámite, enlace a su ficha, etapas condicionales marcadas, totales "aprox."; y `src/componentes/SelectorVariante.tsx` (grupo de radios accesible) que recalcula totales en el cliente
- [ ] T064 [US3] Implementar `src/app/(guia)/rutas/page.tsx` (lista de rutas publicadas con su meta) y `src/app/(guia)/rutas/[slug]/page.tsx` con su `not-found.tsx` (404 y acceso al buscador)
- [ ] T065 [US3] Agregar rutas al buscador: incluir rutas (nombre y meta) e `rutas[]` de cada trámite en `src/lib/busqueda/indice.ts`; mostrar rutas en los resultados de `src/componentes/Buscador.tsx` y el filtro por ruta sincronizado con `?ruta=` combinable con `?q=` (FR-007); ampliar `tests/unit/busqueda.test.ts` con "titular" que devuelve la ruta "Quiero titularme"
- [ ] T066 [US3] En `src/app/(guia)/tramites/[slug]/page.tsx`, mostrar las rutas a las que pertenece el trámite con el trámite anterior y siguiente en cada una (escenario 4 de US3)

### Implementation for User Story 3 — cuentas y avance

- [ ] T067 [P] [US3] Crear las colecciones de acceso solo desde el servidor (sin lectura pública ni del panel) en `src/collections/`: `EstudiantesHabilitados.ts` (`codigo` "único; normalizado", `documentoHash` "argon2id del DNI (8 dígitos) o carné de extranjería (9–12 letras y números); nunca en claro", `nombre` "solo nombres de pila", `condicion` `matriculado | egresado`), `Cuentas.ts` (`estudiante` "relación única", `ultimoIngreso`), `Sesiones.ts` (`cuenta`, `tokenHash` único, `expiraEn`), `TramitesRealizados.ts` ("único por cuenta y tramite"), `VariantesElegidas.ts` ("único por cuenta, ruta y grupoVariante"), `IntentosIngreso.ts` (`clave`, `fallos`, `ventanaDesde`, `bloqueadoHasta`); borrado en cascada desde `Cuentas`; registrarlas en `src/payload.config.ts`
- [ ] T068 [P] [US3] Crear `src/lib/auth/documento.ts`: `hashDocumento` y `verificarDocumento` con `@node-rs/argon2` (argon2id, parámetros OWASP), normalización (sin espacios, en mayúsculas) y validación "DNI de exactamente 8 dígitos o carné de extranjería de 9 a 12 letras y números"; validación del código "letras, números y guiones, 4 a 20 caracteres"
- [ ] T069 [P] [US3] Crear `src/lib/auth/sesion.ts`: token aleatorio de 256 bits, guarda su SHA-256 en `Sesiones`, cookie `guia_sesion` `httpOnly`, `Secure`, `SameSite=Lax`, 30 días renovables; `obtenerCuentaActual()`, `cerrarSesion()`
- [ ] T070 [P] [US3] Crear `src/lib/auth/intentos.ts`: bloqueo de 15 min al 5.º fallo en 15 min por código normalizado y límite de 30 intentos/15 min por IP guardada como hash con `IP_HASH_SAL`; purga de registros de más de 24 h al registrar intentos
- [ ] T071 [P] [US3] Crear `src/lib/auth/origen.ts`: rechaza con 403 las peticiones que cambian datos sin encabezado `Origin` del propio sitio (CSRF)
- [ ] T072 [US3] Implementar `src/app/api/estudiantes/sesion/route.ts` (`POST` y `DELETE`) según `contracts/api-estudiantes.md`: mismo mensaje para código inexistente y documento incorrecto, creación de la cuenta en el primer ingreso, sin datos personales en logs (depende de T067–T071)
- [ ] T073 [US3] Implementar `src/app/api/estudiantes/avance/route.ts` (`GET ?ruta=` y `DELETE`), `src/app/api/estudiantes/avance/tramites/[slugTramite]/route.ts` (`PUT`), `src/app/api/estudiantes/avance/variantes/route.ts` (`PUT`, 422 `VARIANTE_INVALIDA`) y `src/app/api/estudiantes/cuenta/route.ts` (`DELETE`) con las respuestas del contrato
- [ ] T074 [US3] Crear `scripts/importar-estudiantes.ts` y el script `pnpm estudiantes:importar <archivo.csv> [--confirmar-bajas]` según `contracts/lista-estudiantes.md`: valida todo antes de escribir, detiene si las bajas superan el 20 %, aplica en una transacción borrando bajas con cuenta, sesiones y avance, e imprime solo conteos
- [ ] T075 [P] [US3] Crear `tests/fixtures/estudiantes-prueba.csv` solo con datos ficticios (códigos, DNI y carnés de extranjería inventados, al menos un estudiante con carné) para pruebas y quickstart
- [ ] T076 [US3] Implementar `src/app/(guia)/ingresar/page.tsx`: aviso de privacidad breve visible antes del formulario (FR-034: qué datos, para qué, cuándo se borran, a quién acudir); formulario de código y documento ("DNI o carné de extranjería") con etiquetas visibles, sin forzar teclado numérico porque el carné lleva letras; mensajes de error de 1 línea; redirección a `?volver=` al ingresar (FR-026)
- [ ] T077 [US3] Añadir el avance a `src/componentes/VistaRuta.tsx`: con sesión, casillas por trámite y barra "N de M" con costo pendiente; marca optimista que vuelve atrás y muestra "No se guardó. Reintentar" si falla la red; sin sesión, tocar una casilla muestra la invitación a ingresar sin perder la ruta; guardar la variante elegida con `PUT /avance/variantes`; los trámites despublicados no cuentan en el avance aunque estén marcados; si la variante elegida ya no existe, mostrar el total "desde" y el aviso de 1 línea para elegir otra
- [ ] T078 [US3] Implementar `src/app/(guia)/mi-cuenta/page.tsx`: saludo con el nombre, "Cerrar sesión" como acción principal, enlace al aviso de privacidad (FR-034), "Borrar mi avance" y "Borrar mi cuenta" con diálogo de confirmación accesible

**Checkpoint**: Las tres historias funcionan y sus pruebas pasan.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Documentación, revisión de calidad y despliegue final.

- [ ] T079 [P] Completar `docs/despliegue.md`: crear la app Node.js y la base PostgreSQL en cPanel, variables de entorno, despliegue por SSH con pnpm, reinicio, AutoSSL y respaldos de la base desde el panel
- [ ] T080 [P] Escribir `docs/carga-de-datos.md` para personal no técnico con apoyo técnico: cómo corregir un trámite en `datos/mpa/`, ejecutar `pnpm datos:validar` y `pnpm datos:cargar`, y cómo importar la lista de estudiantes y borrar el CSV después
- [ ] T081 [P] Actualizar `README.md` con propósito del proyecto, requisitos (Node.js 24, pnpm), comandos principales y enlaces a `docs/` y `specs/`
- [ ] T082 Revisar privacidad en todo `src/` y `scripts/`: ningún `console.log` ni error con documento, código o nombre; cookies con atributos correctos; colecciones de estudiantes sin acceso público ni desde el panel
- [ ] T083 Ejecutar Lighthouse en móvil (3G) sobre `/`, una ficha y una ruta; corregir hasta Accesibilidad ≥ 95 y contenido visible en < 3 s; verificar que la búsqueda responde en < 1 s (SC-004)
- [ ] T084 Revisar **todos** los trámites contra su página del PDF con una persona distinta de quien transcribió; resolver con Secretaría Académica los `pendiente-revision` de `docs/pendientes-mpa.md`; registrar en ese archivo el visto bueno final de Secretaría Académica y publicar con `pnpm datos:cargar` (SC-001)
- [ ] T085 Desplegar la versión completa en el cPanel siguiendo `docs/despliegue.md` y ejecutar los 15 escenarios de `specs/001-consulta-tramites/quickstart.md` en un celular real

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: sin dependencias. T008 (prueba en el hosting) depende de T001 y T007.
- **Foundational (Phase 2)**: depende de Setup; bloquea todas las historias. Las transcripciones
  T024–T039 dependen de T009 (esquema) y T023 (oficinas); T040 depende de todas ellas y de T017.
- **US1 (Phase 3)** y **US2 (Phase 4)**: dependen solo de Foundational; pueden hacerse en paralelo.
- **US3 (Phase 5)**: depende de Foundational. T065 modifica archivos de US1 y T066 de US2, así que se
  hacen después de esas historias. El resto de US3 puede avanzar en paralelo.
- **Polish (Phase 6)**: depende de las historias que se vayan a entregar.

### Within Each User Story

- Pruebas primero y fallando; luego colecciones → librerías → API → páginas.
- T072–T073 dependen de T067–T071. T077 depende de T073 y T063. T074 depende de T067 y T068.

### Parallel Opportunities

- Setup: T002–T006 en paralelo.
- Foundational: T010–T012, T015, T018–T022 en paralelo; las 16 transcripciones T024–T039 en paralelo.
- US1: T041–T044, T046–T047 en paralelo.
- US3: T054–T058 en paralelo; T062–T063 en paralelo; T067–T071 y T075 en paralelo.

---

## Parallel Example: Transcripción del MPA (Phase 2)

```bash
Task: "Transcribir el proceso 8 en datos/mpa/procesos/08-certificados-y-constancias.json"
Task: "Transcribir el proceso 9 en datos/mpa/procesos/09-bachiller-tecnico.json"
Task: "Transcribir el proceso 10 en datos/mpa/procesos/10-titulo-profesional-tecnico.json"
```

## Parallel Example: User Story 3

```bash
Task: "Crear src/lib/auth/documento.ts (argon2id)"
Task: "Crear src/lib/auth/sesion.ts (cookie httpOnly)"
Task: "Crear src/lib/auth/intentos.ts (bloqueo 5 fallos / 15 min)"
Task: "Crear src/lib/auth/origen.ts (CSRF)"
```

---

## Implementation Strategy

### MVP First (User Story 1 + User Story 2)

1. Phase 1: Setup, incluida la prueba de humo en el cPanel (T008).
2. Phase 2: Foundational, con todo el MPA transcrito y cargado.
3. Phase 3 (US1) y Phase 4 (US2): búsqueda y ficha. Las dos son P1: buscar sin poder ver la ficha no
   entrega valor, por eso el MVP incluye ambas.
4. **STOP and VALIDATE**: quickstart escenarios 1–5, `pnpm test` y `pnpm test:e2e`; desplegar.

### Incremental Delivery

1. MVP (US1 + US2) → desplegar y mostrar al IES.
2. US3 consulta de rutas (T059–T066) → desplegar.
3. US3 cuentas y avance (T067–T078) → desplegar tras importar la lista oficial.
4. Polish → entrega final.

---

## Notes

- [P] = archivos distintos y sin dependencias pendientes.
- Hacer commit después de cada tarea o grupo lógico, con mensajes en español.
- La lista oficial de estudiantes (CSV) y el PDF nunca se suben al repositorio.
- Detenerse en cada checkpoint para validar la historia por separado.
