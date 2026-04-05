# Retail Store Performance
**Tipo:** Demo / Migración QlikView → Power BI
**Estado:** En curso — F3 Desarrollo
**Última actualización:** 2026-04-05

## Descripción

Dashboard interactivo para análisis de desempeño de tiendas retail en tres dimensiones:
ventas vs presupuesto, ventas de alimentos frescos y satisfacción de clientes.
Migrado desde QlikView como proyecto demo del repositorio.

468 tiendas en múltiples países (USA, UK, Alemania, Dinamarca, España, Japón).
Datos históricos: 2014–2015.

## Acceso rápido

| Recurso | Ruta |
|---------|------|
| Informe | `Retail Store Performance.pbix` |
| PRD | `01_Requerimientos/PRD.md` |
| Contexto | `01_Requerimientos/Context.md` |
| Plan de trabajo | `00_Admin/Plan_Trabajo.md` |
| CLAUDE.md | `CLAUDE.md` |

## Escenarios analíticos

1. **Desempeño de tiendas** — Ventas reales vs presupuesto, YoY, ranking tiendas, mapa geográfico
2. **Fresh Food** — Ventas por categoría, APSD, mismas tiendas, vs objetivo
3. **Satisfacción de clientes** — Score por área de foco (limpieza, servicio, infraestructura)

## Estado del modelo semántico

| Elemento | Estado |
|----------|--------|
| Tablas | Renombrar de Dim/Fact a nombres de negocio |
| Relaciones | Pendiente de crear en esquema estrella |
| Tabla Medidas | Pendiente de crear |
| Medidas DAX | Pendiente (~25 medidas) |
| Power Query | Corrección de rango fechas pendiente |
| BPA | Pendiente de validar |
