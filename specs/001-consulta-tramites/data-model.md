# Data Model: Consulta de Trámites Institucionales

**Fecha**: 2026-12-02 · **Spec**: [spec.md](./spec.md) · **Research**: [research.md](./research.md)

Cada entidad es una colección de Payload sobre PostgreSQL. Las listas internas (requisitos, pasos,
etapas) son campos `array` de la colección dueña. Todos los registros tienen `createdAt` y `updatedAt`
automáticos; `updatedAt` es la "fecha de última actualización" que se muestra (FR-020).

## Contenido del MPA

### Proceso

| Campo | Tipo | Reglas |
|---|---|---|
| numero | entero | 1–16, único (numeración de la sección IV del MPA) |
| nombre | texto | obligatorio, único |
| slug | texto | único, derivado del nombre |

### Oficina

Catálogo de áreas y cargos que intervienen (Mesa de partes, Caja, Secretaría Académica, Jefe de
Unidad Administrativa, Coordinador de área académica, Dirección General, Comisión de admisión, MINEDU…).

| Campo | Tipo | Reglas |
|---|---|---|
| nombre | texto | obligatorio, único; solo el nombre (clarificación 3: sin ubicación ni horario) |
| slug | texto | único |

### Trámite

| Campo | Tipo | Reglas |
|---|---|---|
| nombre | texto | obligatorio (p. ej. "Constancia de no adeudar") |
| slug | texto | único, estable; es el enlace compartible `/tramites/{slug}` (FR-011) |
| proceso | relación → Proceso | obligatoria |
| subproceso | texto | opcional; letra o variante del MPA (p. ej. "b) Admisión por exoneración – A") |
| descripcion | texto | obligatoria, máx. 2 líneas en pantalla (~200 caracteres) (principio VII) |
| textoManual | texto largo | opcional; párrafo introductorio original del MPA, completo, mostrado plegado (FR-003) |
| costoSoles | decimal (2) | ≥ 0; `null` solo si `costoTipo` ≠ `monto` |
| costoTipo | enum | `monto` · `gratuito` · `consultar-caja` (FR, User Story 2 escenario 4) |
| porcentajeUit | decimal | opcional, referencia |
| anioUit | entero | obligatorio si hay `porcentajeUit` (p. ej. 2025) |
| notasPago | texto largo | opcional; se muestra plegado |
| plazoDias | entero | opcional; días hábiles |
| plazoTexto | texto | obligatorio (p. ej. "01 día hábil"), tal como el MPA |
| oficinaInicio | relación → Oficina | obligatoria; regla FR-005 (primer paso del estudiante, por defecto Secretaría Académica) |
| requisitos | array | ≥ 1 elemento: `{ orden, texto, condicional: boolean }` |
| pasos | array | ≥ 1 elemento: `{ numero, responsables: relación[] → Oficina, descripcion, decision?: texto }` |
| paginaMpa | entero | obligatorio, 1–102 (FR-003) |
| estado | enum | ver estados |

**Estados del trámite**

```text
borrador ──► pendiente-revision ──► publicado ──► despublicado
                 ▲      │                │             │
                 └──────┘ (corrección)   └─────────────┘ (republicar)
```

- Solo `publicado` aparece en búsquedas, rutas y fichas (FR-004).
- Un enlace a un trámite `despublicado` o inexistente muestra el aviso "ya no está vigente" con acceso
  al buscador.

### Ruta

| Campo | Tipo | Reglas |
|---|---|---|
| nombre | texto | obligatorio, único (p. ej. "Quiero titularme") |
| slug | texto | único; enlace `/rutas/{slug}` |
| meta | texto | obligatoria, 1 línea |
| descripcion | texto | opcional, máx. 2 líneas |
| etapas | array | ≥ 2 elementos (ver Etapa de ruta) |
| aprobada | boolean | debe ser `true` para publicarse (FR-016) |
| estado | enum | `borrador` · `publicado` · `despublicado` |

### Etapa de ruta (elemento de `Ruta.etapas`)

| Campo | Tipo | Reglas |
|---|---|---|
| orden | entero | ≥ 1; las etapas de un mismo grupo de variante comparten orden |
| tramite | relación → Trámite | obligatoria; el trámite debe estar `publicado` para mostrar la etapa |
| tipo | enum | `obligatoria` · `condicional` |
| condicion | texto | obligatorio si `tipo = condicional` (p. ej. "En caso corresponda") |
| grupoVariante | texto | opcional; etapas con el mismo grupo son alternativas excluyentes (p. ej. `modalidad-titulacion`) |
| etiquetaVariante | texto | obligatorio si hay `grupoVariante` (p. ej. "Por trabajo de aplicación") |

**Validaciones**: no se repite un trámite en la misma ruta salvo como alternativa; cada grupo de
variante tiene ≥ 2 opciones; los órdenes son consecutivos.

**Cálculos** (research §10): costo total = obligatorias + variante elegida (o la de menor costo si el
estudiante aún no elige, rotulado "desde"); condicionales aparte; plazo total = suma de `plazoDias`,
"aprox.". Si un trámite tiene `costoTipo` ≠ `monto`, el total se marca "+ montos por confirmar".

## Estudiantes y avance

### EstudianteHabilitado (lista oficial del IES)

| Campo | Tipo | Reglas |
|---|---|---|
| codigo | texto | obligatorio, único; normalizado (sin espacios, mayúsculas) |
| documentoHash | texto | argon2id del documento de identidad: DNI (8 dígitos) o carné de extranjería (9–12 letras y números); nunca se guarda en claro (FR-029) |
| nombre | texto | obligatorio; solo nombres de pila, para saludar ("Hola, Ana") |
| condicion | enum | `matriculado` · `egresado` (FR-028) |

Solo lo modifica `pnpm estudiantes:importar`. Acceso de lectura restringido al servidor.

### Cuenta

| Campo | Tipo | Reglas |
|---|---|---|
| estudiante | relación → EstudianteHabilitado | obligatoria, única (1 cuenta por estudiante) |
| ultimoIngreso | fecha | se actualiza al iniciar sesión |

Se crea en el primer ingreso válido (FR-027). Se borra (con sesiones, trámites realizados y variantes):
- a pedido del estudiante desde "Mi cuenta" (FR-025);
- al salir de la lista oficial en una importación (FR-031).

### Sesión

| Campo | Tipo | Reglas |
|---|---|---|
| cuenta | relación → Cuenta | obligatoria; borrado en cascada |
| tokenHash | texto | SHA-256 del token de la cookie; único |
| expiraEn | fecha | 30 días desde el último uso |

### TramiteRealizado

Representa el "Avance de ruta" de la spec, guardado por trámite para que una marca valga en todas las
rutas que lo incluyen (FR-024).

| Campo | Tipo | Reglas |
|---|---|---|
| cuenta | relación → Cuenta | obligatoria; borrado en cascada |
| tramite | relación → Trámite | obligatoria |
| realizadoEn | fecha | fecha de la marca |

Único por (`cuenta`, `tramite`). Desmarcar borra el registro. Si el trámite se despublica, la marca se conserva pero no cuenta en el avance.

### VarianteElegida

| Campo | Tipo | Reglas |
|---|---|---|
| cuenta | relación → Cuenta | obligatoria; borrado en cascada |
| ruta | relación → Ruta | obligatoria |
| grupoVariante | texto | debe existir en esa ruta |
| tramite | relación → Trámite | debe ser una opción de ese grupo |

Único por (`cuenta`, `ruta`, `grupoVariante`). Si la ruta deja de tener ese grupo o esa opción, el registro se borra y la ruta vuelve al total "desde".

**Avance mostrado** = trámites de la ruta (obligatorios + variante elegida) con registro en
`TramiteRealizado` / total de esos trámites. Si la ruta cambia, las marcas de trámites que siguen en
ella se conservan y el avance se recalcula solo (Edge Cases).

### IntentoIngreso

| Campo | Tipo | Reglas |
|---|---|---|
| clave | texto | código normalizado, o `ip:{hash de IP}` para el límite general |
| fallos | entero | fallos en la ventana actual |
| ventanaDesde | fecha | inicio de la ventana de 15 min |
| bloqueadoHasta | fecha | opcional |

Al 5.º fallo por código → `bloqueadoHasta = ahora + 15 min` (FR-030). Un ingreso válido reinicia el
contador. La IP se guarda solo como hash con sal, y los registros se purgan tras 24 h.

## Relaciones

```text
Proceso 1──* Trámite *──* Oficina (oficinaInicio, responsables de pasos)
Ruta 1──* Etapa *──1 Trámite
EstudianteHabilitado 1──0..1 Cuenta 1──* Sesión
                               Cuenta 1──* TramiteRealizado *──1 Trámite
                               Cuenta 1──* VarianteElegida *──1 Ruta
```
