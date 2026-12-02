# Contrato: API de estudiantes (sesión, avance y cuenta)

Base: `/api/estudiantes`. Cuerpos en JSON UTF-8. La sesión viaja en la cookie `guia_sesion`
(`httpOnly`, `Secure`, `SameSite=Lax`, 30 días). Las peticiones que cambian datos exigen el encabezado
`Origin` del propio sitio (protección CSRF). Ninguna respuesta ni log incluye el documento de identidad.

Errores con forma común:

```json
{ "error": { "codigo": "NO_AUTENTICADO", "mensaje": "Inicia sesión para guardar tu avance." } }
```

## POST `/sesion` — Iniciar sesión (FR-027, FR-030)

Petición:

```json
{ "codigo": "2023-ETI-015", "documento": "12345678" }
```

| Caso | HTTP | Respuesta |
|---|---|---|
| Código y documento coinciden con la lista | 200 | `{ "nombre": "Ana" }` + cookie; crea la cuenta si no existe |
| Formato inválido (documento que no es DNI de 8 dígitos ni carné de extranjería de 9–12 letras/números; código fuera de 4–20 caracteres) | 400 | `DATOS_INVALIDOS` |
| Código inexistente o documento incorrecto | 401 | `NO_VERIFICADO` — "No pudimos verificar tus datos. Si el problema sigue, acude a Secretaría Académica." (mismo mensaje en ambos casos) |
| 5 fallos en 15 min para el código, o 30 intentos en 15 min desde la misma IP | 429 | `BLOQUEADO` + `reintentarEn` (segundos); no revela si el código existe |

## DELETE `/sesion` — Cerrar sesión

204; borra la sesión y la cookie. Idempotente.

## GET `/avance?ruta={slug}` — Avance en una ruta (FR-022)

Requiere sesión (401 `NO_AUTENTICADO` si no).

```json
{
  "ruta": "quiero-titularme",
  "variantes": { "modalidad-titulacion": "titulo-trabajo-aplicacion" },
  "realizados": ["constancia-efsrt", "certificado-de-estudios"],
  "total": 5,
  "hechos": 2,
  "costoPendienteSoles": 2150.00
}
```

404 `RUTA_NO_ENCONTRADA` si la ruta no existe o no está publicada.

## PUT `/avance/tramites/{slugTramite}` — Marcar o desmarcar (FR-022, FR-024)

Petición: `{ "realizado": true }` · Respuesta 200 con el mismo cuerpo que `GET /avance` si se envía
`?ruta={slug}`, o `{ "realizado": true }` sin él. Idempotente. 404 si el trámite no está publicado.

## PUT `/avance/variantes` — Elegir variante (FR-018)

Petición: `{ "ruta": "quiero-titularme", "grupo": "modalidad-titulacion", "tramite": "titulo-examen-suficiencia" }`
· 200 con el cuerpo de `GET /avance` · 422 `VARIANTE_INVALIDA` si el trámite no es opción de ese grupo.

## DELETE `/avance` — Borrar todo mi avance (FR-025)

204; borra `TramiteRealizado` y `VarianteElegida` de la cuenta. Conserva la cuenta.

## DELETE `/cuenta` — Borrar mi cuenta (FR-025)

204; borra cuenta, sesiones y avance, y la cookie. El registro de `EstudianteHabilitado` se conserva
(viene de la lista oficial), así el estudiante puede volver a ingresar y empezar de cero.
