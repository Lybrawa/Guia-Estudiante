# Contrato: Páginas públicas de la guía

Rutas de URL que la guía expone a los estudiantes. Todas son mobile-first (desde 360 px), cumplen
WCAG 2.1 AA y funcionan sin sesión salvo donde se indica.

| URL | Contenido | Acción principal (principio VII) | Sesión |
|---|---|---|---|
| `/` | Buscador, rutas destacadas y procesos agrupados (FR-010) | Buscar | No |
| `/?q={texto}&ruta={slug}` | Resultados filtrados por nombre y/o ruta (FR-006, FR-007); el estado del buscador vive en la URL para poder compartirlo | Abrir un trámite | No |
| `/tramites/{slug}` | Ficha del trámite (FR-012, FR-013): costo, plazo, oficina de inicio y responsables con ícono + etiqueta; requisitos en viñetas; pasos numerados; notas plegadas; rutas a las que pertenece con trámite anterior/siguiente; fecha de actualización | Ver requisitos | No |
| `/rutas` | Lista de rutas publicadas con su meta | Elegir ruta | No |
| `/rutas/{slug}` | Secuencia de trámites con costo y plazo; totales; selector de variante; con sesión, casillas y barra de avance (FR-017, FR-018, FR-022) | Marcar avance (con sesión) / abrir trámite | Opcional |
| `/ingresar?volver={url}` | Aviso de privacidad breve (FR-034) y formulario de código + documento (DNI o carné de extranjería); al ingresar vuelve a `volver` (FR-026) | Ingresar | No |
| `/mi-cuenta` | Nombre, aviso de privacidad (FR-034), botón "Borrar mi avance", botón "Borrar mi cuenta" con confirmación, cerrar sesión | Cerrar sesión | Sí |

## Estados obligatorios en cada página

- **Cargando**: indicador visible; animación ≤ 300 ms o estática con `prefers-reduced-motion`.
- **Sin resultados**: mensaje de 1 línea + enlace "Ver todos los trámites por proceso".
- **No vigente / no existe** (`/tramites/{slug}` o `/rutas/{slug}`): código HTTP 404, aviso breve y
  acceso al buscador.
- **Error de red al marcar avance**: la casilla vuelve a su estado anterior y aparece "No se guardó.
  Reintentar".

## Formato de datos visibles

- Costo: `S/ 1 550.00` como dato principal; debajo, si existe, `28.182 % UIT 2025` como referencia.
  `costoTipo = gratuito` → "Gratuito"; `consultar-caja` → "Consultar en Caja".
- Plazo: texto del MPA (p. ej. "60 días hábiles"); totales de ruta como "aprox. 150 días hábiles".
- Fecha de actualización: `Actualizado el 2 dic. 2026`.
