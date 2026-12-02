# Feature Specification: Consulta de Trámites Institucionales

**Feature Branch**: `001-consulta-tramites`

**Created**: 2026-12-02

**Status**: Draft

**Input**: User description: "Quiero una funcionalidad en la que los estudiantes deban consultar cada trámite institucional del tecnológico, son muchos trámites que están en un PDF del cual deberás extraer la información. Cada trámite tiene requisitos, costo, duración estimada, responsable, oficina y pasos para conseguirlo. La búsqueda de cada trámite debe ser por nombre y/o ruta de trámite."

**Fuente de contenido**: `MANUAL-DE-PROCESOS-MPA.pdf`, el Manual de Procesos Académicos (MPA) 2025-2031
del IES Público "Manuel Antonio Hierro Pozo". Es un documento escaneado de 102 páginas que organiza los
trámites en 16 procesos numerados, cada uno con subprocesos (p. ej. "8. Obtención de certificados y/o
constancias › c) Constancia de no adeudar"). Cada trámite del manual trae una tabla de **requisitos,
costo (S/) y plazo de atención**, un **procedimiento secuencial** (n.º, responsable y descripción de
cada paso) y un **flujograma** por áreas.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Buscar un trámite por nombre (Priority: P1)

Una estudiante necesita una constancia de estudios. Abre la guía en su celular, escribe "constancia" en
el buscador y ve al instante la lista de trámites que coinciden. Elige "Constancia de estudios" y llega
a su ficha.

**Why this priority**: es la puerta de entrada a toda la información; sin búsqueda, los ~31 trámites del
manual son tan difíciles de encontrar como en el PDF.

**Independent Test**: con los trámites cargados, escribir parte del nombre de cualquier trámite y
comprobar que aparece en los resultados y que se abre su ficha.

**Acceptance Scenarios**:

1. **Given** los trámites del MPA están cargados, **When** el estudiante escribe "constancia",
   **Then** ve todos los trámites cuyo nombre contiene esa palabra (ingreso, egreso, no adeudar,
   estudios).
2. **Given** el buscador, **When** el estudiante escribe "convalidacion" sin tilde o "CONVALIDACIÓN"
   en mayúsculas, **Then** obtiene los mismos resultados que con "convalidación".
3. **Given** el buscador, **When** el estudiante escribe un término sin coincidencias,
   **Then** ve un mensaje breve de "sin resultados" y un acceso para explorar los trámites por proceso.

---

### User Story 2 - Consultar la ficha completa de un trámite (Priority: P1)

Al abrir un trámite, el estudiante ve de un vistazo cuánto cuesta, cuánto demora, dónde iniciarlo y
quién lo atiende. Debajo encuentra los requisitos como lista para revisar y los pasos como una
secuencia visual numerada.

**Why this priority**: es el valor real de la funcionalidad: que el estudiante sepa qué llevar, cuánto
pagar y a dónde ir sin leer el manual.

**Independent Test**: abrir la ficha de cualquier trámite y verificar campo por campo que coincide con
la página correspondiente del MPA.

**Acceptance Scenarios**:

1. **Given** la ficha de "Admisión ordinaria", **When** el estudiante la abre, **Then** ve el costo
   (S/ 300.00, equivalente al 5.456 % de la UIT), el plazo (01 día hábil), la oficina donde se inicia,
   los responsables y los 6 requisitos del manual.
2. **Given** una ficha, **When** el estudiante revisa los pasos, **Then** los ve en el orden del
   procedimiento secuencial del manual, cada uno con su responsable y una descripción breve.
3. **Given** una ficha con notas largas (p. ej. condiciones de pago), **When** se muestra,
   **Then** las notas aparecen plegadas bajo demanda y no ocupan la vista inicial.
4. **Given** un trámite cuyo costo no figura en el manual, **When** se muestra la ficha,
   **Then** el costo aparece como "Gratuito" o "Consultar en Caja" según indique el manual, nunca vacío.

---

### User Story 3 - Seguir una ruta de trámites hacia una meta (Priority: P2)

Un estudiante de último ciclo quiere titularse, pero el manual no tiene un único trámite que lo explique
todo. En la guía elige la ruta "Quiero titularme" y ve, en orden, los trámites que necesita: constancia
de experiencias formativas (EFSRT), certificado de estudios, constancia de no adeudar, grado de
bachiller técnico y título profesional técnico. Ve también el costo total y el tiempo total estimados.

**Why this priority**: resuelve la mayor dificultad del manual, que describe cada trámite por separado
sin decir cuáles se encadenan para una meta. Depende de que las fichas (User Story 2) existan.

**Independent Test**: abrir una ruta y comprobar que lista sus trámites en orden, que cada uno enlaza a
su ficha y que el costo y plazo totales son la suma de los trámites de la ruta.

**Acceptance Scenarios**:

1. **Given** la ruta "Quiero titularme", **When** el estudiante la abre, **Then** ve los trámites en el
   orden en que debe realizarlos, cada uno con su costo y plazo, y un toque lleva a su ficha.
2. **Given** una ruta, **When** se muestra, **Then** indica el costo total y el plazo total estimados,
   aclarando qué trámites son opcionales o dependen del caso ("en caso corresponda").
3. **Given** el buscador, **When** el estudiante escribe "titular" o "bachiller", **Then** ve tanto los
   trámites como las rutas cuyo nombre o meta coincide.
4. **Given** la ficha de un trámite que forma parte de una o más rutas, **When** el estudiante la abre,
   **Then** ve a qué rutas pertenece y qué trámite va antes y después en cada una.
5. **Given** una ruta con variantes (p. ej. titularse por trabajo de aplicación o por examen de
   suficiencia), **When** el estudiante llega a ese punto, **Then** elige la variante y la ruta muestra
   los trámites, costos y plazos que corresponden a su elección.
6. **Given** un estudiante con sesión iniciada en la ruta "Quiero titularme", **When** marca
   "Certificado de estudios" como realizado, **Then** ve su avance actualizado (p. ej. 2 de 5) y, al
   entrar desde otro dispositivo, encuentra el mismo avance.

---

### Edge Cases

- Un trámite tiene variantes dentro de un subproceso (p. ej. "Admisión por exoneración" incluye
  "Deportistas calificados y estudiantes talentosos" y "Servicio militar voluntario"): cada variante
  con requisitos o costos propios se trata como un trámite distinto dentro de la misma ruta.
- Un paso tiene varios responsables (p. ej. "Postulante / Mesa de partes") o una decisión
  ("¿Cumple requisitos?"): se muestran todos los responsables y la consecuencia de no cumplir.
- El costo se expresa en soles y en porcentaje de la UIT: el monto en soles del MPA es el oficial y se
  muestra como dato principal; el porcentaje aparece solo como referencia "según UIT 2025". Si cambia
  la UIT, la guía no recalcula nada: el monto cambia solo cuando el IES lo actualiza.
- El texto del manual es ilegible o ambiguo en el escaneo: el dato se marca para revisión y no se
  publica hasta confirmarlo con Secretaría Académica.
- El estudiante busca con errores de tipeo leves (p. ej. "constansia"): se muestran resultados
  aproximados.
- El estudiante abre un enlace compartido a un trámite que ya no existe: ve un aviso breve y un acceso
  al buscador.
- El estudiante marca avance y se cae la conexión: la marca no se da por guardada hasta confirmarse y
  el estudiante ve que debe reintentar.
- Una ruta cambia (se agrega o quita un trámite) después de que el estudiante registró avance: se
  conservan las marcas de los trámites que siguen en la ruta y el avance se recalcula.
- Un trámite que el estudiante marcó se despublica: la marca se conserva pero no cuenta en el avance;
  si el trámite se vuelve a publicar, vuelve a contar.
- Se elimina de una ruta la variante que el estudiante había elegido: su elección se borra, la ruta
  vuelve a mostrar el total "desde" y el estudiante ve un aviso de 1 línea para elegir otra.
- Un estudiante con código y documento correctos no figura en la lista (p. ej. se matriculó después de la
  última carga): ve un mensaje breve que le indica acudir a Secretaría Académica, y puede seguir
  consultando sin sesión.
- Un estudiante sale de la lista en una actualización (se tituló o se retiró): su cuenta y su avance se
  borran en esa actualización (FR-031); si vuelve a la lista más adelante, empieza con una cuenta nueva.
- La lista que se carga viene vacía o incompleta por error: no se aplica (FR-032), para no borrar
  cuentas por accidente.
- Conexión lenta o caída durante la consulta: el estudiante ve un estado de carga y, si falla, un
  mensaje con opción de reintentar.

## Requirements *(mandatory)*

### Functional Requirements

**Contenido**

- **FR-001**: El sistema MUST incluir todos los trámites descritos en la sección V del MPA, uno por cada
  subproceso o variante con requisitos propios: como mínimo los 32 del inventario de Assumptions. Si
  la transcripción encuentra otra variante con requisitos o costo propios, se agrega como trámite y se
  actualiza el inventario.
- **FR-002**: Cada trámite MUST registrar: nombre, ruta, descripción breve, requisitos, costo
  (monto oficial en soles y, como referencia, el porcentaje de UIT con su año si el MPA lo indica), plazo de atención (duración estimada), oficina de
  inicio, responsables, pasos ordenados (número, responsable y descripción) y notas adicionales.
- **FR-003**: Los datos de cada trámite (requisitos, costo, plazo, responsables y pasos) MUST
  transcribirse fielmente del MPA, sin resumirlos ni cambiar su sentido; cada trámite MUST conservar la
  referencia a la página del manual de donde proviene. Solo la descripción introductoria se resume a
  un máximo de 2 líneas (~200 caracteres) por el principio VII; el párrafo original del manual se
  conserva completo y se muestra plegado como "Texto del manual".
- **FR-004**: Cada trámite MUST verificarse contra el MPA antes de publicarse. Quien transcribe MUST
  marcar como "pendiente de revisión" todo dato ilegible en el escaneo, ambiguo o que contradiga otra
  parte del manual; esos trámites no se muestran a los estudiantes hasta que Secretaría Académica
  confirme el dato.
- **FR-005**: La oficina de inicio MUST ser la del primer paso que realiza el estudiante (p. ej. Mesa
  de partes). Si ese paso nombra al estudiante junto con una oficina (p. ej. "Postulante / Mesa de
  partes"), la oficina de inicio es la oficina nombrada. Si el manual no indica ninguna, MUST
  registrarse como "Secretaría Académica".

**Búsqueda y navegación**

- **FR-006**: Los estudiantes MUST poder buscar trámites por nombre, con coincidencias parciales y sin
  distinguir mayúsculas, minúsculas ni tildes.
- **FR-007**: Los estudiantes MUST poder buscar rutas por su nombre o meta, y filtrar los trámites por
  la ruta a la que pertenecen, combinando ese filtro con la búsqueda por nombre.
- **FR-008**: Los resultados MUST actualizarse mientras el estudiante escribe y mostrar, por trámite, su
  nombre, ruta, costo y plazo. Se ordenan por parecido con lo escrito (primero los que contienen el
  texto exacto) y, a igual parecido, por número de proceso.
- **FR-009**: El sistema MUST tolerar errores de tipeo leves (una o dos letras) al buscar por nombre.
- **FR-010**: Los estudiantes MUST poder explorar los trámites agrupados por proceso sin escribir nada.
- **FR-011**: Cada trámite MUST tener un enlace propio que se pueda compartir y abrir directamente.

**Ficha del trámite (alineada con los principios I y VII de la constitución)**

- **FR-012**: La ficha MUST mostrar en la vista inicial (lo visible sin desplazarse en una pantalla de
  360×640 px), con íconos y etiquetas, el costo, el plazo, la oficina de inicio y los responsables. De cada oficina se muestra solo su nombre, tal como figura en
  el MPA; ubicación, horario y contacto quedan fuera de alcance.
- **FR-013**: Los requisitos MUST mostrarse como lista de viñetas y los pasos como secuencia visual
  numerada; las notas y detalles de más de 2 líneas (~200 caracteres), como las condiciones de pago o
  el texto completo del manual, MUST quedar plegados bajo demanda.
- **FR-014**: La consulta de trámites y rutas MUST funcionar sin iniciar sesión; solo el seguimiento del
  avance (FR-022) requiere cuenta.

**Rutas de trámites**

- **FR-015**: El sistema MUST ofrecer rutas: secuencias ordenadas de trámites relacionados que llevan a
  una meta del estudiante (p. ej. "Quiero titularme"). Un trámite MAY pertenecer a varias rutas.
- **FR-016**: Las rutas MUST construirse a partir de las dependencias del MPA (requisitos de un trámite
  que son el resultado de otro). El enfoque de rutas está aprobado por la institución (2026-12-02);
  toda ruta nueva o modificada que no figure en Assumptions MUST aprobarse de la misma forma antes de
  publicarse.
- **FR-017**: La vista de una ruta MUST mostrar los trámites en orden como secuencia visual, marcar los
  opcionales o condicionales, y calcular el costo total y el plazo total estimados. El costo total
  suma las etapas obligatorias; las condicionales se muestran aparte ("+ S/ X si corresponde"). El
  plazo total es la suma de los plazos uno tras otro y se rotula "aprox.". Si algún trámite de la ruta
  no tiene monto fijo ("Consultar en Caja"), el total se marca "+ montos por confirmar".
- **FR-018**: Una ruta MUST permitir variantes alternativas en un punto (p. ej. modalidad de
  titulación), mostrando los totales según la variante elegida. Mientras no se elija ninguna, el total
  usa la variante más económica y se rotula "desde S/ X".
- **FR-019**: La primera versión MUST incluir al menos las rutas listadas en Assumptions.

**Datos y mantenimiento**

- **FR-020**: Cada trámite y cada ruta MUST mostrar la fecha de su última actualización.
- **FR-021**: Los trámites y rutas MUST guardarse como contenido estructurado (no dentro del código),
  de modo que la funcionalidad de administración prevista pueda editarlos sin cambiar esta
  funcionalidad (principio III de la constitución).

**Seguimiento del avance en rutas**

- **FR-022**: Un estudiante con cuenta MUST poder marcar y desmarcar como realizado cada trámite de una
  ruta, y ver su avance (trámites hechos sobre el total y costo pendiente estimado).
- **FR-023**: El avance MUST guardarse en el servidor asociado a la cuenta del estudiante, de modo que
  lo vea igual desde cualquier dispositivo al iniciar sesión.
- **FR-024**: Marcar un trámite en una ruta MUST reflejarse en todas las rutas del estudiante que
  incluyan ese mismo trámite.
- **FR-025**: Por el principio IV de la constitución, la cuenta MUST guardar solo los datos mínimos
  para identificar al estudiante y su avance; el estudiante MUST poder borrar su avance y su cuenta,
  y ningún otro estudiante MUST poder ver su avance.
- **FR-026**: Un visitante sin sesión que intente marcar un trámite MUST ver una invitación breve a
  iniciar sesión, sin perder la ruta que estaba viendo.
- **FR-027**: El estudiante MUST iniciar sesión con su código de estudiante y su documento de
  identidad, que el sistema compara con la lista oficial de estudiantes que entrega el IES. El
  documento puede ser DNI (exactamente 8 dígitos) o carné de extranjería (de 9 a 12 caracteres, letras
  y números), según figure en la lista. El código admite letras, números y guiones (4 a 20
  caracteres) y se compara sin distinguir mayúsculas ni espacios. La cuenta se crea automáticamente
  en el primer ingreso válido; no hay registro abierto.
- **FR-028**: La lista oficial MUST incluir a los estudiantes matriculados y a los egresados que aún
  no se titulan, ya que la ruta "Quiero titularme" es para ellos. Secretaría Académica la entrega al
  cerrar la matrícula de cada semestre y después de cada entrega de títulos, o cuando lo necesite.
  Mientras no exista el panel de administración, la carga la realiza el apoyo técnico.
- **FR-029**: El documento de identidad MUST guardarse protegido de la misma forma que una contraseña
  (nunca legible) y MUST NOT mostrarse en ninguna pantalla; de la lista solo se guardan código,
  documento protegido, nombres de pila y condición.
- **FR-030**: Tras 5 intentos fallidos de inicio de sesión para un mismo código en 15 minutos, el
  sistema MUST bloquear nuevos intentos con ese código durante 15 minutos. Además MUST limitar a 30 los
  intentos cada 15 minutos desde una misma conexión, para frenar a quien pruebe muchos códigos. En
  ambos casos el mensaje no revela si el código existe.
- **FR-031**: Cuando un estudiante deja de figurar en la lista oficial (al titularse o retirarse), su
  cuenta, su avance y su registro de estudiante habilitado MUST borrarse definitivamente al aplicar esa
  actualización de la lista.
- **FR-032**: Una actualización de la lista MUST NOT aplicarse si dejaría fuera a más del 20 % de los
  estudiantes habilitados actuales, salvo confirmación expresa de quien la carga; tampoco se aplica
  parcialmente si alguna fila es inválida.
- **FR-033**: La sesión MUST durar 30 días desde el último uso y el estudiante MUST poder cerrarla en
  cualquier momento desde "Mi cuenta".
- **FR-034**: Antes del primer ingreso, la pantalla de inicio de sesión MUST mostrar un aviso de
  privacidad breve (Ley N.º 29733): qué datos se usan (código, documento protegido y nombres de pila
  de la lista oficial, y el avance), para qué (guardar el avance), cuándo se borran (al salir de la
  lista o cuando el estudiante lo pida) y a quién acudir (Secretaría Académica). Ingresar implica
  aceptarlo; el aviso queda siempre accesible desde "Mi cuenta".

**Estados de cada pantalla**

- **FR-035**: Cada pantalla (inicio y búsqueda, ficha, lista y vista de ruta, inicio de sesión y mi
  cuenta) MUST definir su estado de carga, su estado vacío cuando aplique y su mensaje de error con
  opción de reintentar, cada uno de 1 línea como máximo.

### Key Entities *(include if feature involves data)*

- **Proceso**: agrupador de primer nivel del MPA (p. ej. "8. Obtención de certificados y/o
  constancias"). Atributos: número, nombre, orden.
- **Trámite**: subproceso o variante que el estudiante puede realizar (p. ej. "Constancia de no
  adeudar"). Atributos: nombre, ruta, descripción breve, costo oficial en soles, porcentaje de UIT de referencia y su año, notas de
  pago, plazo de atención, oficina de inicio, página de referencia del MPA, estado (borrador,
  pendiente de revisión, publicado, despublicado), fecha de última actualización. Pertenece a un
  Proceso.
- **Requisito**: documento o condición que el estudiante presenta (p. ej. "Anexo 1 – FUT Solicitud del
  proceso"). Atributos: descripción, orden. Pertenece a un Trámite.
- **Paso**: etapa del procedimiento secuencial. Atributos: número, responsables, descripción.
  Pertenece a un Trámite.
- **Responsable / Oficina**: área o cargo que interviene (Mesa de partes, Caja, Secretaría Académica,
  Jefe de Unidad Administrativa, Coordinador de área académica, Dirección General, Comisión de
  admisión, entre otros). Se relaciona con pasos y con la oficina de inicio de un trámite.
- **Ruta**: meta del estudiante que encadena varios trámites (p. ej. "Quiero titularme"). Atributos:
  nombre, meta, descripción breve, estado de validación, fecha de última actualización. Contiene
  Etapas ordenadas.
- **Etapa de ruta**: posición de un Trámite dentro de una Ruta. Atributos: orden, si es obligatoria
  u opcional/condicional, condición ("en caso corresponda") y grupo de variante cuando hay
  alternativas (p. ej. trabajo de aplicación o examen de suficiencia).
- **Estudiante habilitado**: registro de la lista oficial del IES. Atributos: código de estudiante,
  documento de identidad protegido (DNI o carné de extranjería), nombres de pila, condición
  (matriculado o egresado). Habilita la creación de una cuenta.
- **Cuenta de estudiante**: identidad del estudiante para guardar su avance, creada en su primer
  ingreso. Atributos: código de estudiante, fecha de creación, fecha del último ingreso. Tiene un Avance de ruta por cada ruta que sigue.
- **Avance de ruta**: estado de una ruta para un estudiante. Atributos: ruta, variante elegida,
  trámites marcados como realizados con su fecha. Pertenece a una Cuenta de estudiante.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: El 100 % de los trámites del inventario está disponible en la guía, y cada uno coincide
  con el manual en costo, plazo, requisitos y pasos. Se verifica revisando **todos** los trámites contra
  su página del PDF: la revisión la hace una persona distinta de quien transcribió, y Secretaría
  Académica firma el visto bueno final.
- **SC-002**: Un estudiante encuentra un trámite conocido y ve su costo y requisitos en menos de 30
  segundos, contados desde que la guía abre en un celular Android de gama media con conexión 3G hasta
  que la ficha muestra el costo.
- **SC-003**: Al menos el 90 % de los intentos encuentra el trámite pedido al primer intento, buscando
  por nombre o por ruta, en una prueba con al menos 10 estudiantes que realizan 5 tareas cada uno
  (p. ej. "averigua cuánto cuesta tu constancia de estudios").
- **SC-004**: Los resultados de búsqueda aparecen en menos de 1 segundo tras dejar de escribir, también
  en conexión móvil 3G.
- **SC-005**: Un estudiante identifica todos los trámites necesarios para titularse y su costo total
  en menos de 1 minuto usando la ruta correspondiente.
- **SC-006**: Las pantallas de búsqueda y ficha pasan la revisión automática de accesibilidad sin
  errores de nivel AA.

## Assumptions

- Los usuarios principales son estudiantes y postulantes del IES; los trámites de admisión se incluyen
  aunque el usuario aún no sea estudiante.
- "Duración estimada" equivale al "plazo de atención" que indica el MPA para cada trámite.
- "Responsable" son los cargos o áreas del procedimiento secuencial; "oficina" es la de inicio del
  trámite (regla de FR-005).
- El MPA vigente (2025-2031) es la única fuente oficial; los flujogramas no se reproducen como imagen,
  su información se refleja en los pasos ordenados y en las decisiones de cada trámite.
- Como el PDF es un escaneo sin texto seleccionable, la extracción requiere transcripción con revisión
  humana; esa revisión la valida Secretaría Académica antes de publicar.
- El PDF original no se publica en la guía; la guía muestra su contenido ya estructurado.
- Los montos se muestran en soles (S/) con dos decimales, tal como aparecen en el manual.
- **Inventario mínimo de trámites (32)**, según el índice del MPA: 1 Admisión (ordinaria; exoneración
  de deportistas calificados y estudiantes talentosos; exoneración por servicio militar voluntario;
  ingreso extraordinario; centro de preparación académica) · 2 Matrícula (ingresantes, ratificación,
  extemporánea) · 3 Reserva de matrícula · 4 Licencia de estudios · 5 Reincorporación ·
  6 Convalidación (entre planes de estudios, por unidades de competencia) · 7 Traslados (interno,
  externo) · 8 Certificados y constancias (constancia de ingreso, de egreso, de no adeudar, de
  estudios; certificado de estudios, certificado modular) · 9 Grado de bachiller técnico · 10 Título
  profesional técnico (por trabajo de aplicación profesional, por examen de suficiencia profesional)
  · 11 Duplicados · 12 Rectificaciones · 13 Programas de formación continua · 14 Experiencias
  formativas en situaciones reales de trabajo · 15 Becas y estímulos · 16 Evaluación de aprendizajes
  (ordinaria, por recuperación, extraordinaria).
- El plazo total de una ruta suma los plazos uno tras otro; en la práctica algunos trámites podrían
  avanzar a la vez, por eso se presenta como aproximado y no como un compromiso del IES.
- Los estudiantes extranjeros figuran en la lista oficial con su carné de extranjería en lugar de DNI.
- **El MPA no define rutas**: describe cada trámite por separado. Las rutas son una propuesta del
  proyecto que se deduce de los requisitos cruzados del manual (p. ej. el título exige certificado de
  estudios, grado de bachiller y constancia de no adeudo; el bachiller exige la constancia de EFSRT).
  La institución aprobó este enfoque el 2026-12-02 (FR-016).
- Rutas iniciales aprobadas:
  - **Quiero ingresar al IES**: admisión (ordinaria, exoneración o ingreso extraordinario) →
    matrícula de ingresantes.
  - **Quiero titularme**: EFSRT → certificado de estudios → constancia de no adeudar → grado de
    bachiller técnico → título profesional técnico (trabajo de aplicación o examen de suficiencia).
  - **Quiero pausar y retomar mis estudios**: reserva de matrícula o licencia de estudios →
    reincorporación.
  - **Quiero cambiar de programa o de institución**: traslado interno o externo → convalidación.
- Los plazos totales de una ruta son la suma de los plazos de atención del manual y se presentan como
  estimación, ya que no incluyen el tiempo que el propio estudiante tarde entre trámites.
- **Fuera de alcance**: la edición de trámites y rutas por el personal (crear, editar, publicar,
  despublicar) se especificará en una funcionalidad aparte de panel de administración. Hasta entonces,
  los cambios de contenido requieren apoyo técnico.

## Clarifications

### Session 2026-12-02

- Q: ¿Qué significa "ruta de trámite"? → A: Una secuencia de trámites relacionados que, juntos,
  completan una meta del estudiante (p. ej. titularse), porque ningún trámite del manual la cubre por
  sí solo. No es la jerarquía del manual ni el recorrido por oficinas.
- Q: ¿La edición de trámites por el personal entra en esta funcionalidad? → A: No; se hará en una
  funcionalidad aparte de panel de administración, que tendrá además otras capacidades propias.
- Q: Como el MPA no define rutas, ¿se requiere validarlas antes de usarlas? → A: El enfoque de rutas y
  las rutas iniciales ya cuentan con aprobación; se avanza sin validación adicional.
- Q: ¿Puede el estudiante marcar los trámites que ya hizo en una ruta para ver su avance? → A: Sí, con
  cuenta de estudiante y el avance guardado en el servidor, visible desde cualquier dispositivo.
- Q: ¿Cómo crea su cuenta el estudiante e inicia sesión? → A: Con código de estudiante y DNI (o carné
  de extranjería para estudiantes extranjeros, según la revisión de la checklist general),
  comparados con la lista oficial de matriculados y egresados que entrega el IES.
- Q: ¿La ficha muestra dónde queda la oficina de inicio y su horario? → A: No; solo el nombre de la
  oficina, como en el manual.
- Q: Cuando cambia la UIT, ¿qué costo muestra la guía? → A: Manda el monto en soles del MPA; el
  porcentaje de UIT es solo referencia y el monto cambia únicamente cuando el IES lo actualiza.
- Q: ¿Cuánto tiempo se guarda la cuenta y el avance de un estudiante? → A: Hasta que deja de figurar en
  la lista oficial (al titularse o retirarse); entonces se borran.
