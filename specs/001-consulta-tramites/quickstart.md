# Quickstart: validar la consulta de trámites

Guía para comprobar de punta a punta que la funcionalidad cumple la [spec](./spec.md). No contiene
código de implementación; los detalles están en [data-model.md](./data-model.md) y en
[contracts/](./contracts/).

## Requisitos previos

- Node.js 24 LTS y pnpm (`pnpm -v`). **Nunca** usar npm, yarn ni npx.
- PostgreSQL local (o una base de desarrollo creada en el cPanel del IES) y su URL de conexión.
- Archivo `.env` copiado de `.env.example` con `DATABASE_URI`, `PAYLOAD_SECRET` y `SESION_SECRET`.
- Una lista de prueba `tests/fixtures/estudiantes-prueba.csv` con datos ficticios (no reales).

## Preparación

```bash
pnpm install
```

```bash
pnpm datos:validar
```

```bash
pnpm datos:cargar
```

```bash
pnpm estudiantes:importar tests/fixtures/estudiantes-prueba.csv
```

```bash
pnpm dev
```

Esperado: `datos:validar` termina sin errores e informa cuántos trámites quedan `publicado` y cuántos
`pendiente-revision`; la guía abre en `http://localhost:3000`.

## Pruebas automáticas

```bash
pnpm test
```

```bash
pnpm test:e2e
```

Esperado: todo en verde, incluida la revisión axe sin errores AA en búsqueda, ficha, ruta, ingreso y
mi cuenta (SC-006).

## Escenarios manuales (en el celular o con la vista de 360 px)

| # | Pasos | Resultado esperado | Cubre |
|---|---|---|---|
| 1 | En el inicio escribir `constancia` | Aparecen las constancias de ingreso, egreso, no adeudar y estudios | US1, FR-006 |
| 2 | Escribir `CONVALIDACION` y luego `constansia` | Mismos resultados que con tildes; el error de tipeo igual encuentra las constancias | FR-006, FR-009 |
| 3 | Escribir `xyz123` | Mensaje "sin resultados" y enlace a ver trámites por proceso | US1 escenario 3 |
| 4 | Abrir "Admisión ordinaria" | S/ 300.00 (5.456 % UIT 2025), 01 día hábil, oficina de inicio, 6 requisitos, pasos numerados; notas de pago plegadas | US2, FR-012, FR-013 |
| 5 | Comparar 5 fichas al azar con su `paginaMpa` del PDF | Costo, plazo, requisitos y pasos coinciden | SC-001 |
| 6 | Abrir `/rutas/quiero-titularme` sin sesión | Trámites en orden con totales "aprox."; elegir "Examen de suficiencia" cambia los totales | US3, FR-017, FR-018 |
| 7 | Tocar una casilla sin sesión | Invitación a ingresar; tras ingresar vuelve a la misma ruta | FR-026 |
| 8 | Ingresar con un código y documento de la lista de prueba y marcar "Certificado de estudios" | Avance "1 de 5"; en otro navegador con la misma cuenta se ve igual | FR-022, FR-023 |
| 9 | Abrir otra ruta que incluya el mismo trámite | Ya aparece marcado | FR-024 |
| 10 | Intentar 5 veces con documento incorrecto | Al 5.º intento: bloqueo de 15 min con mensaje que no revela si el código existe | FR-030 |
| 11 | En "Mi cuenta", borrar la cuenta | Se cierra la sesión; al volver a ingresar el avance empieza en cero | FR-025 |
| 12 | Importar una lista que omite al 30 % de los estudiantes | La importación se detiene sin cambios | Edge Cases, FR-031 |
| 13 | Importar una lista que omite a 1 estudiante con cuenta | Su cuenta y avance desaparecen; ya no puede ingresar | FR-031 |
| 14 | Activar "reducir movimiento" en el sistema y recorrer la guía | No hay animaciones de desplazamiento | Principio VII |
| 15 | Cambiar el costo de un trámite en el JSON y ejecutar `pnpm datos:cargar` | La ficha muestra el nuevo costo sin redesplegar | FR-021, principio III |
