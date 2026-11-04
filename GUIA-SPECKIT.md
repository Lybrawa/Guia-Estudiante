# Guía de Spec Kit — Proyecto "Guía - Estudiante"

> Instalado el 2026-11-04 · Spec Kit CLI `1.3.1.dev0` · Agente: **Claude Code** · Scripts: **PowerShell** · Gestor de dependencias: **pnpm 12.8.1**

Esta guía explica qué quedó instalado, cómo funciona Spec Kit, **qué definir primero** y el paso a paso para construir el proyecto dejando todo documentado.

---

## 1. ¿Qué es Spec Kit?

Spec Kit (de GitHub) aplica **Spec-Driven Development (SDD)**: en vez de pedirle código a la IA directamente, primero se escribe *qué* se quiere y *por qué* (la especificación), luego *cómo* (el plan técnico), luego *en qué pasos* (tareas) y al final se implementa. Cada fase genera un documento Markdown que queda en el repositorio, así que **la documentación se produce sola mientras construyes**.

```
Constitución ──► Especificación ──► (Aclarar) ──► Plan ──► Tareas ──► (Analizar) ──► Implementar
 principios         QUÉ y POR QUÉ     dudas        CÓMO      PASOS      coherencia      CÓDIGO
 (una vez)          (por funcionalidad ───────────────────────────────────────────────────────►)
```

---

## 2. Qué quedó instalado

| Herramienta | Dónde | Para qué |
|---|---|---|
| `uv` | paquete de Python (`python -m uv`) | Gestor que instala el CLI de Spec Kit |
| `specify` (CLI) | `C:\Users\rogge\.local\bin\specify.exe` (ya está en el PATH; reabre la terminal) | Inicializar proyectos, revisar instalación, extensiones |
| Repositorio Git | esta carpeta (rama `main`, **sin commits aún**) | Spec Kit crea una rama por funcionalidad |
| **pnpm** 12.8.1 (Node v26) | global | **Único** gestor de dependencias del proyecto |

> **Nota:** Spec Kit (`specify`) es una herramienta de Python y se instala con `uv`; eso no cambia. **pnpm** es el gestor de las dependencias de *tu aplicación* (React, Vite, etc.).

### pnpm en este proyecto

- `package.json` declara `"packageManager": "pnpm@12.8.1"` y un `preinstall` con `only-allow pnpm`: si alguien ejecuta `npm install` o `yarn`, la instalación se rechaza.
- `.npmrc` con `engine-strict=true` (respeta las versiones de Node/pnpm declaradas).
- `CLAUDE.md` le indica a Claude que **siempre** use pnpm en el plan, las tareas y la implementación.
- El lockfile oficial es `pnpm-lock.yaml` (se sube a Git). Nunca debe aparecer `package-lock.json` ni `yarn.lock`.

| En lugar de… | Usa |
|---|---|
| `npm install` | `pnpm install` |
| `npm install paquete` | `pnpm add paquete` |
| `npm install -D paquete` | `pnpm add -D paquete` |
| `npm uninstall paquete` | `pnpm remove paquete` |
| `npm run dev` | `pnpm dev` |
| `npx herramienta` | `pnpm dlx herramienta` |
| `npm create vite@latest` | `pnpm create vite` |

### Estructura de la carpeta

```
Guia - Estudiante/
├── .claude/skills/            ← Comandos /speckit-* que usa Claude
│   ├── speckit-constitution/  speckit-specify/  speckit-clarify/
│   ├── speckit-plan/          speckit-checklist/ speckit-tasks/
│   ├── speckit-analyze/       speckit-implement/ speckit-converge/
│   └── speckit-git-*/         (ramas, commits, validación)
├── .specify/
│   ├── memory/constitution.md ← Principios del proyecto (se llena con /speckit-constitution)
│   ├── templates/             ← Plantillas de spec, plan, tasks, checklist
│   ├── scripts/powershell/    ← Scripts que usan los comandos
│   ├── extensions/git/        ← Extensión de flujo de ramas (git-config.yml)
│   └── workflows/speckit/     ← Flujo completo automatizado
├── specs/                     ← (se crea al usar /speckit-specify) una carpeta por funcionalidad
├── package.json               ← packageManager: pnpm + bloqueo de npm/yarn
├── pnpm-lock.yaml             ← lockfile de pnpm
├── .npmrc                     ← configuración de pnpm
├── CLAUDE.md                  ← reglas permanentes para Claude (usar pnpm, español)
├── .gitignore
└── GUIA-SPECKIT.md            ← este archivo
```

Cuando crees tu primera funcionalidad aparecerá algo así:

```
specs/001-registro-estudiantes/
├── spec.md          ← QUÉ (historias de usuario, requisitos, criterios de aceptación)
├── plan.md          ← CÓMO (stack, arquitectura, decisiones)
├── research.md      ← investigación técnica que justifica el plan
├── data-model.md    ← entidades y relaciones
├── contracts/       ← APIs / interfaces
├── quickstart.md    ← cómo probar la funcionalidad
├── checklists/      ← listas de calidad de requisitos
└── tasks.md         ← pasos numerados de implementación
```

---

## 3. Cómo abrirlo

1. En la app de Claude (pestaña **Code**), abre una **sesión nueva** con esta carpeta como directorio de trabajo (las skills se cargan al iniciar la sesión).
2. Escribe `/speckit` y deberían aparecer los comandos.
3. Opcional: haz el commit inicial para tener un punto de partida limpio:
   ```bash
   git add . && git commit -m "Inicializa Spec Kit"
   ```

Comandos útiles del CLI (en una terminal nueva):

```bash
specify check
```

```bash
uv tool upgrade specify-cli
```

---

## 4. ⭐ Qué definir PRIMERO (antes de escribir un solo comando)

Spec Kit es tan bueno como lo que le das. Antes de empezar, responde estas preguntas (puedes copiarlas a un archivo `docs/00-definicion-inicial.md` y llenarlas). Con ellas alimentarás `/speckit-constitution` y `/speckit-specify`.

### 4.1 Visión y problema (alimenta la especificación)
- **¿Qué problema resuelve "Guía - Estudiante"?** (ej. los estudiantes no encuentran trámites, fechas, contactos, reglamentos…)
- **¿Para quién?** Tipos de usuario: estudiante de nuevo ingreso, estudiante regular, coordinador/administrador, etc.
- **¿Qué institución/área lo usará y quién lo mantendrá cuando termine el servicio social?**
- **¿Cómo sabremos que funciona?** (métricas: "un estudiante encuentra un trámite en < 3 clics", "el admin publica un aviso en < 2 min").

### 4.2 Alcance del MVP (primera versión)
- Lista de 3 a 6 funcionalidades **imprescindibles**. Ej.:
  1. Consultar trámites y requisitos
  2. Calendario académico
  3. Directorio de contactos/oficinas
  4. Avisos publicados por administración
  5. Preguntas frecuentes con buscador
- Lista de lo que **NO** entra en el MVP (igual de importante).

### 4.3 Restricciones (alimenta la constitución)
- Plataforma: ¿web, app móvil, ambas? ¿Debe funcionar bien en celular?
- Presupuesto/hosting: ¿gratuito (GitHub Pages, Vercel, Firebase…) o servidor de la institución?
- ¿Requiere inicio de sesión? ¿Con correo institucional?
- Datos personales: ¿se guardan datos de estudiantes? (implica privacidad y seguridad)
- Accesibilidad e idioma (español, lectura fácil, contraste).
- Fecha límite y horas disponibles.
- Tecnologías que tú (o quien lo mantenga) ya dominan.

### 4.4 Principios (la constitución)
Ejemplos de principios razonables para este proyecto:
1. **Mobile-first y accesible** (WCAG AA).
2. **Simplicidad**: la solución más simple que cumpla; nada que la institución no pueda mantener.
3. **Contenido editable sin programar** (el personal debe poder actualizar avisos/trámites).
4. **Privacidad**: mínimo de datos personales; nunca secretos en el repositorio.
5. **Pruebas** en las funcionalidades críticas antes de darlas por terminadas.
6. **Documentación en español** en cada funcionalidad.

> **Regla de oro:** en la constitución y la especificación habla del **qué y por qué**. El **stack tecnológico** (React, Firebase, etc.) se decide en `/speckit-plan`, no antes.

---

## 5. Flujo de trabajo paso a paso

### Paso 0 — Constitución (una sola vez)
```
/speckit-constitution Crea los principios del proyecto "Guía - Estudiante", una guía digital para estudiantes de [institución]. Principios: mobile-first y accesible (WCAG AA), simplicidad y mantenibilidad por personal no técnico, contenido editable sin programar, privacidad de datos de estudiantes, pruebas en funcionalidades críticas, documentación en español. Restricciones: hosting gratuito, entrega antes de [fecha], pnpm como único gestor de dependencias (prohibido npm/yarn).
```
📄 Resultado: `.specify/memory/constitution.md`. **Léelo y corrígelo**: todo lo demás se valida contra él.

### Paso 1 — Especificar una funcionalidad
```
/speckit-specify Quiero que los estudiantes puedan consultar los trámites escolares (inscripción, constancias, bajas, titulación). Cada trámite muestra requisitos, costo, oficina responsable, horario y pasos. Deben poder buscar por nombre y filtrar por categoría. Un administrador puede crear, editar y ocultar trámites.
```
- Crea la rama `001-...` y `specs/001-.../spec.md`.
- Describe **comportamiento y usuarios**, no tecnología.
- Una funcionalidad = un `/speckit-specify`. No metas todo el sistema en uno.

### Paso 2 — Aclarar (recomendado)
```
/speckit-clarify
```
Te hará preguntas sobre ambigüedades (¿quién es admin?, ¿qué pasa si no hay resultados?…) y anota las respuestas en el spec. **Hazlo siempre antes de planear.**

### Paso 3 — Planear (aquí sí eliges tecnología)
```
/speckit-plan Aplicación web responsiva con [ej. React + Vite], datos en [ej. Firebase Firestore], autenticación con correo institucional para administradores, despliegue en [ej. Vercel]. Gestor de dependencias: pnpm (pnpm create vite, pnpm add, pnpm dev). Priorizar simplicidad.
```
> Verifica que `plan.md` diga **pnpm** en "Technical Context" y que `quickstart.md` use `pnpm install` / `pnpm dev`. Si la plantilla crea su propio `package.json` en una subcarpeta, conserva el campo `"packageManager"` o crea un `pnpm-workspace.yaml`.
📄 Genera `plan.md`, `research.md`, `data-model.md`, `contracts/`, `quickstart.md`. Revisa que respete la constitución.

### Paso 4 — Checklist de calidad (opcional)
```
/speckit-checklist
```
"Pruebas unitarias para los requisitos": detecta requisitos incompletos o ambiguos.

### Paso 5 — Tareas
```
/speckit-tasks
```
📄 `tasks.md` con tareas numeradas, ordenadas por dependencias y marcadas `[P]` las que pueden hacerse en paralelo.

### Paso 6 — Analizar (recomendado)
```
/speckit-analyze
```
Revisa coherencia entre spec, plan y tareas (requisitos sin tarea, contradicciones, violaciones a la constitución). No modifica nada; corrige lo que reporte.

### Paso 7 — Implementar
```
/speckit-implement
```
Ejecuta las tareas de `tasks.md` y las va marcando como hechas. Revisa el resultado, pruébalo con `quickstart.md` y haz commit.

### Paso 8 — Cerrar la funcionalidad
- `git add . && git commit -m "feat: trámites escolares"` (o usa `/speckit-git-commit`).
- Fusiona la rama a `main`.
- Repite desde el **Paso 1** para la siguiente funcionalidad.

### Comandos extra
| Comando | Uso |
|---|---|
| `/speckit-converge` | Revisa el código existente contra el spec y agrega como tareas lo que falte |
| `/speckit-git-feature` | Crear rama de funcionalidad manualmente |
| `/speckit-git-validate` | Validar que estás en una rama de funcionalidad correcta |
| `/speckit-git-remote` | Conectar con un repositorio remoto (GitHub) |
| `/speckit-git-commit` | Commit con mensaje estándar |

---

## 6. Buenas prácticas

- **Revisa cada documento antes de avanzar.** La IA puede equivocarse; corregir un `spec.md` cuesta minutos, corregir código cuesta horas.
- **Funcionalidades pequeñas**: mejor 6 specs chicos que 1 gigante.
- **Si cambia un requisito, cambia primero el spec** y regenera plan/tareas; no parches el código directamente.
- **Haz commit al final de cada fase** (o activa `auto_commit` en `.specify/extensions/git/git-config.yml`).
- **Sube el repo a GitHub** (`/speckit-git-remote`) para que la institución conserve el proyecto y su documentación.
- La carpeta `specs/` es tu **documentación del proyecto** para el reporte de servicio social: requisitos, decisiones técnicas y avance quedan registrados por funcionalidad.

## 7. Orden sugerido de funcionalidades

1. `001` Estructura base + navegación + página de inicio
2. `002` Trámites y requisitos (consulta + búsqueda)
3. `003` Calendario académico
4. `004` Directorio de oficinas y contactos
5. `005` Panel de administración (editar contenido)
6. `006` Avisos / noticias
7. `007` Preguntas frecuentes

*(Ajústalo según lo que definas en la sección 4.)*

## 8. Problemas comunes

| Problema | Solución |
|---|---|
| `specify` no se reconoce | Cierra y abre la terminal (el PATH ya se actualizó). |
| No aparecen los `/speckit-*` | Abre una **sesión nueva** de Claude Code con esta carpeta como directorio. |
| `specify check` dice que falta `claude` | Normal si usas la app de escritorio y no el CLI `claude`; no afecta. |
| `npm install` falla con "Use pnpm install" | Es intencional: usa `pnpm install`. |
| Aparece un `package-lock.json` | Bórralo y ejecuta `pnpm install`; pide a Claude que use pnpm (ya está en `CLAUDE.md`). |
| pnpm avisa de una versión nueva | Opcional: actualízalo y cambia `"packageManager"` en `package.json` a la nueva versión. |
| Error de política de ejecución de scripts `.ps1` | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` en PowerShell. |
| Reinstalar/actualizar plantillas | `specify init --here --force --integration claude --script ps --ignore-agent-tools` (haz commit antes: sobrescribe plantillas). |

Más información: <https://github.com/github/spec-kit>
