# Plan de Trabajo — Retail Store Performance
**Tipo:** Demo / Migración QlikView → Power BI
**Fecha inicio:** 2026-04-05
**Fecha entrega:** Sin fecha fija — proyecto demo

## Fases y tareas

| Fase | Tarea | Herramienta | Estado | Fecha |
|------|-------|-------------|--------|-------|
| F0 Admin | Crear estructura proyecto | Claude Code | ✓ Hecho | 2026-04-05 |
| F0 Admin | Generar CLAUDE.md, README, docs base | Claude Code | ✓ Hecho | 2026-04-05 |
| F1 Requerimientos | Context.md desde FDD | Claude Code | Pendiente | — |
| F1 Requerimientos | PRD.md desde FDD + TDD + Variables QV | Claude Code | Pendiente | — |
| F3 Desarrollo | Renombrar tablas (Dim/Fact → negocio) | `standardize-naming-conventions` | Pendiente | — |
| F3 Desarrollo | Renombrar columnas a español PascalCase | `standardize-naming-conventions` | Pendiente | — |
| F3 Desarrollo | Crear relaciones (esquema estrella) | `connect-pbid` / MCP | Pendiente | — |
| F3 Desarrollo | Crear tabla Medidas + ~25 medidas DAX | `c-sharp-scripting` | Pendiente | — |
| F3 Desarrollo | Corregir Power Query (fechas, steps) | `power-query` skill | Pendiente | — |
| F3 Desarrollo | Validar BPA | `bpa-rules` + `review-semantic-model` | Pendiente | — |
| F4 Entregables | Migrar .pbix a formato PBIR (.pbip) | `pbip:pbip` | Pendiente | — |
| F4 Entregables | Diseñar páginas del informe | Power BI Desktop | Pendiente | — |

## Pendientes técnicos conocidos

- `prmOrigenDatos` debe actualizarse si se mueven los CSVs a `03_Desarrollo/Datos/`
- `LinkTable` debe eliminarse del modelo (bridge QlikView innecesario)
- Rango de fechas en `Calendario` incorrecto: 2013-2014 → corregir a 2014-2015
- Workaround `ReplaceValue(".",",")` en Percent y StoreGeoLocations → reemplazar por tipo nativo
