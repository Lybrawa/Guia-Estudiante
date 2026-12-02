# Contrato: Lista oficial de estudiantes (archivo CSV)

Archivo que entrega Secretaría Académica para habilitar el inicio de sesión (FR-027, FR-028). **Nunca
se sube al repositorio** (`*.csv` de estudiantes va en `.gitignore`) y se borra del equipo tras
importarlo.

## Formato

- Codificación UTF-8, separador coma, primera fila con encabezados exactos:

```csv
codigo,documento,nombres,condicion
2023-ETI-015,12345678,Ana María,matriculado
2019-MEC-102,87654321,Luis,egresado
2024-ENF-033,CE0012345,Mariana,matriculado
```

| Columna | Regla |
|---|---|
| `codigo` | obligatorio, único en el archivo; se normaliza (sin espacios, en mayúsculas) |
| `documento` | obligatorio: DNI de exactamente 8 dígitos o carné de extranjería de 9 a 12 letras y números |
| `nombres` | obligatorio; solo nombres de pila, sin apellidos (minimización, principio IV) |
| `condicion` | `matriculado` o `egresado` (egresados sin título; FR-028) |

## Importación

```bash
pnpm estudiantes:importar ./lista-estudiantes.csv
```

1. Valida todas las filas; si alguna falla, informa el número de fila y el motivo (sin mostrar el documento)
   y no cambia nada.
2. Compara con los habilitados actuales: altas, cambios (documento, nombres o condición) y bajas.
3. Si las bajas superan el 20 % de los habilitados actuales, se detiene sin cambios. Para continuar a
   propósito: `pnpm estudiantes:importar ./lista.csv --confirmar-bajas`.
4. Aplica todo en una transacción. Las bajas se borran definitivamente con su cuenta, sesiones y
   avance (FR-031).
5. Imprime solo conteos: `Altas: 120 · Cambios: 8 · Bajas: 95 · Total habilitados: 1 410`.
