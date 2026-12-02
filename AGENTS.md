# Guía - Estudiante

Proyecto de Servicio Social desarrollado con **Spec Kit** (Spec-Driven Development). Ver `GUIA-SPECKIT.md`.

## Reglas obligatorias

- **Gestor de dependencias: pnpm (únicamente).** Nunca usar `npm install`, `npm i`, `yarn` ni `npx` para dependencias del proyecto.
  - Instalar todo: `pnpm install`
  - Agregar dependencia: `pnpm add <paquete>` · desarrollo: `pnpm add -D <paquete>`
  - Quitar: `pnpm remove <paquete>`
  - Ejecutar scripts: `pnpm <script>` (ej. `pnpm dev`, `pnpm test`, `pnpm build`)
  - Ejecutar binarios sin instalar: `pnpm dlx <herramienta>` (en lugar de `npx`)
  - Crear proyectos con plantillas: `pnpm create <plantilla>` (ej. `pnpm create vite`)
  - El lockfile válido es `pnpm-lock.yaml`; nunca generar `package-lock.json` ni `yarn.lock`.
- En `/speckit-plan`, el `plan.md` debe declarar pnpm como gestor de paquetes, y en `/speckit-tasks` / `/speckit-implement` todos los comandos de instalación y ejecución deben usar pnpm.
- Documentación, specs y comentarios en español.
