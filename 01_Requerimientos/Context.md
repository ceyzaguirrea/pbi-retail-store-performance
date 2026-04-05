# Contexto del Proyecto — Retail Store Performance

## Contexto del negocio

Cadena retail multinacional con presencia en USA, UK, Alemania, Dinamarca, España y Japón.
Opera **468 tiendas** organizadas en una jerarquía de 3 niveles: Region Market → District → Store.
Cada región tiene un Region Market Manager, cada distrito un District Manager, y cada tienda un Store Manager.

El negocio tiene tres grandes áreas de seguimiento operativo:
1. **Desempeño financiero** (NOE — Net Operating Earnings): ventas reales vs presupuesto mensual
2. **Fresh Food Initiative**: ventas de alimentos frescos por categoría, medidas en promedio por tienda por día (APSD)
3. **Guest Experience (GEC)**: satisfacción del cliente medida con encuestas en ~90 dimensiones agrupadas en focos (Limpieza, Servicio al Cliente, Infraestructura, Surtido, Calidad)

## Problema

El sistema de reportería actual está en **QlikView** (legacy). La organización necesita migrar a Power BI para:
- Reducir costos de licenciamiento QlikView
- Aprovechar las capacidades de Power BI Service (Mobile, Power Apps, Teams integration)
- Estandarizar sobre la plataforma Microsoft 365 ya adoptada

## Objetivo

Replicar el dashboard QlikView en Power BI como solución demo, demostrando que los tres escenarios analíticos
pueden implementarse en Power BI con iguales o mejores capacidades de visualización y drill-down.

## Fuentes de datos

| Fuente | Tipo | Contenido | Observaciones |
|--------|------|-----------|---------------|
| Stores.csv | CSV | Maestro de tiendas — jerarquía, manager, tipo | JOIN con StoreLocations.csv |
| StoreLocations.csv | CSV | País, ciudad, código postal, clave geo por tienda | JOIN con Stores.csv |
| StoreGeoLocations.csv | CSV | Lat/Long por geocódigo | Vinculada a Tiendas via GeoCodeKey |
| Category.csv | CSV | 11 categorías de Fresh Food | PK: CategoryID |
| SurveyCategory.csv | CSV | 90 mediciones de encuesta con jerarquía Área > Foco | PK generado: MeasurementID |
| Earnings.csv | CSV | Ventas reales por Fecha+Tienda | DateStoreKey = Fecha_Tienda |
| EarningsBudget.csv | CSV | Presupuesto por Fecha+Tienda | DateStoreKey = Fecha_Tienda |
| FreshFoodSales.csv | CSV | Ventas frescos por Fecha+Tienda+Categoría | Incluye flag Same_Store |
| CustomerSatisfaction.csv | CSV | Score y conteo de respuestas por Fecha+Tienda+Medición | 710K+ filas |
| Include100.csv | CSV | Slicer: mostrar tiendas >100% presupuesto | Tabla técnica |
| Percent.csv | CSV | Slicer: valores decimales 0–1 en pasos de 0.05 | Tabla técnica |
| LinkTable.csv | CSV | Bridge QlikView (Date+Store+DateStoreKey) | **No se carga** — innecesaria en estrella |

## Modelo conceptual (esquema estrella)

```
                    ┌─────────────┐
                    │  Calendario  │
                    │  (Fecha PK) │
                    └──────┬──────┘
                           │ 1:*
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
┌──────────────────┐ ┌────────────┐ ┌──────────────────────┐
│ DesempeñoTiendas │ │VentasFrescos│ │ SatisfacciónClientes │
│ Actual, Budget   │ │ Sales      │ │ Score, _AnswerCount   │
└──────────────────┘ └────────────┘ └──────────────────────┘
          ▲                ▲  ▲                ▲
          │ 1:*            │  │ 1:*            │ 1:*
          │            1:* │  │             1:*│
   ┌──────┴──────┐   ┌─────┘  └──────────┐  ┌┴──────────────────┐
   │   Tiendas   │   │   Categorías       │  │  PreguntasEncuesta │
   │(IdTienda PK)│   │ (IdCategoría PK)   │  │  (IdMedición PK)   │
   └──────┬──────┘   └────────────────────┘  └────────────────────┘
          │ 1:*
   ┌──────┴──────────────┐
   │ UbicacionesGeográf. │
   │ (GeoCodeKey)        │
   └─────────────────────┘
```

## Alcance

### Dentro del alcance
- Modelo semántico completo (estrella) con medidas DAX
- 4 páginas del informe: Executive Dashboard, Sales Analysis, Store Performance (mapa), Customer Insights
- Filtros: Año, Mes, Región, Distrito, Tienda, Categoría
- Drill-down: Region → District → Store
- Semáforos de cumplimiento (Verde/Amarillo/Rojo)

### Fuera del alcance
- RLS (Row-Level Security) — demo sin usuarios reales
- Refresco automático programado — demo estático
- Integración con sistemas en producción

## Usuarios

| Perfil | Cantidad | Acceso | Necesidad principal |
|--------|----------|--------|---------------------|
| Ejecutivos (C-Level) | ~5 | Todo el negocio | KPIs globales, tendencias |
| Directores Regionales | ~10 | Su región | Comparación de distritos |
| Gerentes de Distrito | ~30 | Su distrito | Tiendas bajo benchmark |
| Gerentes de Tienda | ~468 | Su tienda | Detalle operativo diario |

> En el demo, todos ven todos los datos (sin RLS). En producción se requeriría RLS por jerarquía.
