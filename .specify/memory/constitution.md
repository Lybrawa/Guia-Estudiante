# Constitución de Guía - Estudiante

Guía digital para estudiantes del IESTP Manuel Antonio Hierro Pozo, desarrollada como proyecto de
Servicio Social mediante Spec-Driven Development (Spec Kit).

## Core Principles

### I. Mobile-First y Accesible (WCAG 2.1 AA)

- Toda interfaz MUST diseñarse primero para pantallas de 360 px de ancho y luego ampliarse a
  tablet y escritorio; ninguna pantalla puede requerir desplazamiento horizontal en móvil.
- Toda página MUST cumplir WCAG 2.1 nivel AA: contraste mínimo 4.5:1 en texto normal y 3:1 en
  texto grande, navegación completa por teclado, foco visible, textos alternativos en imágenes,
  etiquetas en formularios y estructura semántica de encabezados.
- Los objetivos táctiles MUST medir al menos 44×44 px.
- Las páginas principales MUST ser usables en conexiones móviles lentas (3G): se SHOULD
  optimizar imágenes y evitar dependencias pesadas que no aporten valor directo al estudiante.
- Cada funcionalidad MUST verificarse con una herramienta automática de accesibilidad
  (p. ej. axe o Lighthouse) sin errores de nivel AA antes de darse por terminada.

**Justificación**: la mayoría de estudiantes accede desde el celular, a menudo con datos
limitados, y la guía debe ser utilizable por todas las personas, incluidas las que tienen
alguna discapacidad.

### II. Simplicidad y Mantenibilidad por Personal No Técnico

- La solución MUST usar la menor cantidad posible de tecnologías, servicios y piezas móviles;
  toda dependencia o capa adicional MUST justificarse por escrito en el `plan.md`.
- Las tareas operativas habituales (publicar contenido, gestionar usuarios administradores,
  respaldar datos) MUST poder realizarse desde una interfaz web, sin terminal ni conocimientos
  de programación.
- Se MUST preferir soluciones estándar, populares y bien documentadas sobre soluciones a medida.
- Se aplica YAGNI: no se construye nada que no esté en una especificación aprobada.

**Justificación**: tras la entrega del Servicio Social, el sistema quedará a cargo de personal
del instituto sin formación técnica; la complejidad innecesaria lo volvería inmantenible.

### III. Contenido Editable sin Programar

- Todo el contenido de la guía (textos, secciones, trámites, horarios, contactos, avisos,
  imágenes y documentos) MUST almacenarse en la base de datos o en un gestor de contenidos, nunca
  codificado dentro del código fuente.
- El personal autorizado MUST poder crear, editar, ordenar, publicar y despublicar contenido
  mediante un panel de administración con editor visual, sin escribir HTML, Markdown ni código.
- Los cambios de contenido MUST reflejarse en el sitio sin necesidad de recompilar ni redesplegar.
- El panel de administración MUST estar protegido con autenticación y roles.

**Justificación**: la información institucional cambia cada ciclo académico y debe poder
actualizarse sin depender de un desarrollador.

### IV. Privacidad de los Datos de Estudiantes (NO NEGOCIABLE)

- El tratamiento de datos personales MUST cumplir la Ley N.º 29733, Ley de Protección de Datos
  Personales del Perú, y su reglamento.
- Se MUST recolectar solo los datos estrictamente necesarios para cada funcionalidad
  (minimización); cada dato personal recolectado MUST justificarse en la especificación.
- Toda comunicación MUST realizarse por HTTPS; las contraseñas MUST almacenarse con hash seguro
  (bcrypt, argon2 o equivalente) y nunca en texto plano.
- Los secretos (credenciales de BD, claves de API) MUST gestionarse con variables de entorno y
  nunca subirse al repositorio.
- Los datos personales MUST NOT exponerse públicamente, registrarse en logs ni compartirse con
  terceros sin consentimiento informado.
- El acceso a datos de estudiantes MUST restringirse por rol al personal autorizado.

**Justificación**: se trata de datos de estudiantes, varios de ellos potencialmente menores de
edad, cuya protección es una obligación legal y ética del instituto.

### V. Pruebas en Funcionalidades Críticas

- Son funcionalidades críticas: autenticación y autorización del panel, creación/edición/
  publicación de contenido, todo flujo que lea o escriba datos personales, y la navegación y
  búsqueda principales de la guía.
- Cada funcionalidad crítica MUST contar con pruebas automatizadas (unitarias o de integración)
  y al menos una prueba de extremo a extremo de su flujo principal.
- Las pruebas MUST ejecutarse con `pnpm test` y pasar antes de integrar cambios a `main` y antes
  de cada despliegue.
- Las funcionalidades no críticas MAY verificarse manualmente, documentando los pasos realizados.

**Justificación**: con un plazo corto y mantenedores no técnicos, las pruebas automáticas
protegen lo esencial sin exigir cobertura total.

### VI. Documentación en Español

- Toda la documentación del proyecto (specs, planes, tareas, README, manuales) y los comentarios
  del código MUST escribirse en español.
- La interfaz de usuario MUST estar en español claro y sencillo, dirigido a estudiantes.
- Se MUST entregar un manual de usuario para administradores de contenido, sin jerga técnica y
  con capturas de pantalla, además de una guía técnica de despliegue y respaldo.

**Justificación**: los usuarios finales y los futuros mantenedores son hispanohablantes, y la
documentación es la base para que el instituto sostenga el sistema.

## Restricciones del Proyecto

- **Hosting**: el sistema MUST desplegarse en un servicio de hosting pagado que incluya base de
  datos integrada (gestionada por el mismo proveedor), con respaldos automáticos y certificado
  HTTPS. La elección concreta del proveedor se justifica en el `plan.md`, priorizando costo
  accesible para el instituto y administración desde panel web.
- **Fecha de entrega**: la fecha objetivo es el 2026-11-20 y puede aplazarse en coordinación con
  el instituto. El alcance de la página web MUST NOT recortarse para cumplir el plazo; si el
  trabajo pendiente no cabe en la fecha, se MUST acordar una nueva fecha de entrega. En ningún
  caso se relajan los principios I, III, IV y V para acelerar la entrega.
- **Gestor de dependencias**: pnpm es el único gestor permitido. Está prohibido usar `npm`,
  `yarn` o `npx` para dependencias del proyecto. El único lockfile válido es `pnpm-lock.yaml`;
  `package-lock.json` y `yarn.lock` MUST NOT existir en el repositorio. Para binarios puntuales se
  usa `pnpm dlx` y para plantillas `pnpm create`.

## Flujo de Desarrollo y Puertas de Calidad

- Todo trabajo sigue el flujo Spec Kit: `/speckit-specify` → `/speckit-clarify` (cuando haya
  ambigüedades) → `/speckit-plan` → `/speckit-tasks` → `/speckit-implement`.
- Cada `plan.md` MUST incluir una verificación de cumplimiento de esta constitución
  (Constitution Check) y declarar pnpm como gestor de paquetes.
- Cada `tasks.md` MUST usar exclusivamente comandos pnpm e incluir tareas de pruebas para las
  funcionalidades críticas y de verificación de accesibilidad.
- Antes de integrar a `main`: `pnpm test` en verde, auditoría de accesibilidad sin errores AA y
  revisión de que no se suban secretos ni datos personales.
- Cada funcionalidad se desarrolla en su propia rama y se integra mediante commits descriptivos
  en español.

## Governance

- Esta constitución prevalece sobre cualquier otra práctica o preferencia del proyecto. Las
  instrucciones de `CLAUDE.md` y `GUIA-SPECKIT.md` la complementan y no pueden contradecirla.
- **Enmiendas**: toda modificación MUST hacerse mediante `/speckit-constitution`, documentarse en
  el Informe de Impacto de Sincronización y registrarse en un commit propio que explique el motivo.
- **Versionado** (SemVer):
  - MAJOR: eliminación o redefinición incompatible de un principio o restricción.
  - MINOR: nuevo principio o sección, o ampliación material de una regla.
  - PATCH: aclaraciones, redacción o correcciones sin cambio semántico.
- **Cumplimiento**: cada plan, conjunto de tareas y revisión de código MUST verificar el
  cumplimiento de estos principios. Toda excepción MUST justificarse en la tabla de seguimiento
  de complejidad del `plan.md`; las excepciones al principio IV no se admiten.

**Version**: 1.1.0 | **Ratified**: 2026-11-16 | **Last Amended**: 2026-11-16
