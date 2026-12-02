# Implementation Plan: Consulta de Trámites Institucionales

**Branch**: `001-consulta-tramites` | **Date**: 2026-12-02 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `specs/001-consulta-tramites/spec.md`

## Summary

Los estudiantes del IES "Manuel Antonio Hierro Pozo" consultan, desde el celular, los ~31 trámites del
Manual de Procesos Académicos (MPA): requisitos, costo, plazo, oficina, responsables y pasos. Los
encuentran por nombre (tolerando tildes y errores de tipeo) o por **rutas**: secuencias aprobadas de
trámites hacia una meta, como "Quiero titularme". Con su código de estudiante y su documento (DNI o carné de extranjería) pueden marcar su
avance en cada ruta, guardado en el servidor.

Enfoque técnico: una sola aplicación web **Next.js + Payload CMS** sobre **PostgreSQL**, desplegada
en el hosting SSD con cPanel del IES (aplicación Node.js con Passenger y PostgreSQL del mismo hosting). Payload guarda trámites y rutas como contenido
estructurado y deja listo el panel que usará la futura funcionalidad de administración (principio
III). El contenido del PDF escaneado se transcribe a archivos de datos versionados y validados, que un
script carga en la base. La búsqueda se hace en el navegador sobre un índice pequeño para que sea
instantánea en 3G. El inicio de sesión de estudiantes es propio (código + documento contra la lista oficial),
con el documento guardado como hash, aviso de privacidad y bloqueo tras 5 intentos.

## Technical Context

**Language/Version**: TypeScript 5.x sobre Node.js 24 LTS (24.22.3 en el "Setup Node.js App" del
cPanel). Se fija en `engines` y en el panel.

**Primary Dependencies**: Next.js (App Router, la versión mayor soportada por Payload 3 al instalar),
Payload CMS 3 con `@payloadcms/db-postgres`, Fuse.js (búsqueda difusa en el cliente), Zod (validación de
datos del MPA y de entradas), `@node-rs/argon2` (hash del DNI), Tailwind CSS (estilos mobile-first)

**Package Manager**: **pnpm** (único permitido; `pnpm-lock.yaml`). Instalación con `pnpm install`,
scripts con `pnpm <script>`, binarios con `pnpm dlx`.

**Storage**: PostgreSQL 13.23 creado desde cPanel en el mismo hosting, incluido en las copias de
respaldo del panel (sin funciones exclusivas de versiones nuevas; ver research.md §1)

**Testing**: Vitest (unitarias e integración contra una base PostgreSQL de prueba), Playwright
(extremo a extremo en viewport de 360 px) y `@axe-core/playwright` (accesibilidad WCAG 2.1 AA).
Todo se ejecuta con `pnpm test` y `pnpm test:e2e`.

**Target Platform**: Navegadores móviles modernos (Chrome Android, Safari iOS) y de escritorio;
servidor: aplicación Node.js de cPanel (Phusion Passenger) ejecutando la salida `standalone` de Next.js

**Project Type**: Aplicación web (servidor y cliente en un mismo proyecto Next.js)

**Performance Goals**: Resultados de búsqueda en < 1 s tras dejar de escribir en 3G (SC-004); ficha de
trámite con contenido visible en < 3 s en 3G en la primera visita

**Constraints**: Mobile-first desde 360 px; WCAG 2.1 AA; `prefers-reduced-motion`; sin datos personales
en logs; HTTPS; secretos solo en variables de entorno; el PDF del MPA y la lista de estudiantes no se
suben al repositorio

**Scale/Scope**: ~31 trámites en 16 procesos, 4 rutas iniciales; ~1 500 estudiantes y egresados
habilitados (estimación); decenas de usuarios simultáneos en temporada de matrícula

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principio / restricción | Cómo lo cumple el plan | Estado |
|---|---|---|
| I. Mobile-first y accesible (WCAG 2.1 AA) | Diseño desde 360 px con Tailwind; objetivos táctiles ≥ 44 px; pruebas e2e en 360 px con axe sin errores AA en búsqueda, ficha, ruta e inicio de sesión | Cumple |
| II. Simplicidad y mantenibilidad | Un solo proyecto y un solo despliegue; búsqueda en el cliente sin servicio extra; Payload se justifica abajo porque evita construir un panel a medida | Cumple (ver Complexity Tracking) |
| III. Contenido editable sin programar | Trámites y rutas viven en PostgreSQL vía colecciones de Payload, no en el código; la ficha se regenera al cambiar el contenido (revalidación bajo demanda), sin redesplegar | Cumple |
| IV. Privacidad (NO NEGOCIABLE) | Solo código, nombres de pila y hash del documento (DNI o carné de extranjería) con argon2id, nunca mostrado; aviso de privacidad antes del primer ingreso; borrado al salir de la lista; bloqueo por intentos; HTTPS; sesiones en cookie `httpOnly` `Secure` `SameSite=Lax`; logs sin código ni DNI; lista CSV fuera del repo | Cumple |
| V. Pruebas en funcionalidades críticas | Inicio de sesión, bloqueo, avance, importación de lista con salvaguarda del 20 %, búsqueda y fidelidad de datos con pruebas automáticas; un e2e por flujo principal | Cumple |
| VI. Documentación en español | Specs, comentarios, README, guía de despliegue y de carga de datos en español | Cumple |
| VII. Claridad visual y mínima fricción | Ficha con costo/plazo/oficina en íconos con etiqueta; requisitos en viñetas; pasos y rutas como secuencia numerada; notas en acordeón; una acción principal por pantalla; animaciones ≤ 300 ms con `prefers-reduced-motion` | Cumple |
| Hosting pagado con BD integrada | Hosting SSD con cPanel del IES: app Node.js + PostgreSQL en la misma cuenta, HTTPS con AutoSSL y respaldos del panel; ver research.md §1 | Cumple (riesgos de despliegue a probar al inicio) |
| pnpm único gestor | Todos los comandos del plan, quickstart y tareas usan pnpm | Cumple |

Resultado: **PASA**. No hay violaciones sin justificar.

**Revisión tras la Fase 1 (diseño)**: **PASA**. El modelo de datos guarda solo código, nombres de pila y
hash del DNI (principio IV); los contratos fijan estados de carga, vacío y error, una acción principal
por página y formato breve de costos (principios I y VII); la lista CSV y el PDF quedan fuera del
repositorio; los contratos de importación y de datos del MPA tienen pruebas previstas (principio V).

## Project Structure

### Documentation (this feature)

```text
specs/001-consulta-tramites/
├── plan.md              # Este archivo
├── research.md          # Fase 0: decisiones técnicas
├── data-model.md        # Fase 1: entidades, validaciones y estados
├── quickstart.md        # Fase 1: guía de validación de punta a punta
├── contracts/           # Fase 1: contratos de interfaces
│   ├── rutas-ui.md
│   ├── api-estudiantes.md
│   ├── datos-mpa.schema.json
│   └── lista-estudiantes.md
├── checklists/
│   └── requirements.md
└── tasks.md             # Fase 2 (/speckit-tasks; no lo crea este comando)
```

### Source Code (repository root)

```text
src/
├── app/
│   ├── (guia)/                    # Sitio público para estudiantes
│   │   ├── page.tsx               # Inicio: buscador + procesos + rutas
│   │   ├── tramites/[slug]/page.tsx
│   │   ├── rutas/page.tsx
│   │   ├── rutas/[slug]/page.tsx
│   │   ├── ingresar/page.tsx      # Inicio de sesión con código + DNI
│   │   └── mi-cuenta/page.tsx     # Borrar avance o cuenta
│   ├── (payload)/                 # Panel y API de Payload (base del futuro panel de administración)
│   └── api/estudiantes/           # Sesión, avance y cuenta (ver contracts/api-estudiantes.md)
├── collections/                   # Procesos, Tramites, Rutas, Oficinas, EstudiantesHabilitados,
│                                  # Cuentas, Avances, IntentosIngreso
├── componentes/                   # Buscador, FichaTramite, SecuenciaPasos, VistaRuta, Acordeon…
├── lib/
│   ├── busqueda/                  # Normalización (tildes, mayúsculas) e índice Fuse.js
│   ├── rutas/                     # Cálculo de totales, variantes y avance
│   ├── auth/                      # Sesión de estudiante, hash de DNI, bloqueo por intentos
│   └── datos/                     # Esquemas Zod del MPA y de la lista de estudiantes
└── payload.config.ts

datos/
└── mpa/                           # Transcripción del MPA (JSON por proceso + rutas.json),
                                   # validada contra contracts/datos-mpa.schema.json

scripts/
├── validar-mpa.ts                 # pnpm datos:validar → revisa datos/mpa/ contra el esquema
├── cargar-mpa.ts                  # pnpm datos:cargar  → upsert de procesos, trámites y rutas
└── importar-estudiantes.ts        # pnpm estudiantes:importar <archivo.csv> (salvaguarda 20 %)

tests/
├── unit/                          # Normalización, búsqueda, totales de ruta, validación de datos
├── integration/                   # Auth, bloqueo, avance, importación de lista (PostgreSQL de prueba)
└── e2e/                           # Playwright + axe en 360 px

docs/
├── despliegue.md                  # Despliegue en cPanel por SSH (Passenger), variables y respaldos
└── carga-de-datos.md              # Cómo actualizar el MPA y la lista de estudiantes
```

**Structure Decision**: Proyecto único Next.js con Payload integrado (Payload 3 corre dentro de la
misma app). Evita separar frontend y backend, deja un solo despliegue y una sola base de datos, y
cumple el principio II. Los datos del MPA viven en `datos/mpa/` como fuente revisable en Git; la base
es la fuente en producción.

## Complexity Tracking

| Decisión | Por qué se necesita | Alternativa más simple descartada porque |
|---|---|---|
| Usar Payload CMS (en vez de solo Next.js + ORM) | El principio III exige que el personal edite trámites sin programar; Payload trae panel de administración, roles y versionado listos y corre dentro de la misma app | Un panel a medida costaría semanas y más código que mantener; un CMS externo (Strapi, headless SaaS) sumaría un segundo servicio y despliegue |
| Inicio de sesión propio para estudiantes (no el de Payload) | El ingreso es con código + DNI contra una lista oficial, sin correo ni contraseña; la auth de Payload asume correo/contraseña | Adaptar la auth de Payload a este flujo es más frágil que un módulo pequeño y probado |
