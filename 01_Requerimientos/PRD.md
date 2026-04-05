# PRD — Retail Store Performance
**Versión:** 1.0
**Fecha:** 2026-04-05
**Estado:** Borrador

---

## 1. Resumen ejecutivo

Dashboard Power BI para análisis de desempeño operativo de una cadena retail multinacional (468 tiendas, 6+ países).
Migración desde QlikView. Tres ejes analíticos: desempeño financiero vs presupuesto, ventas de alimentos frescos
y satisfacción de clientes. Datos históricos 2014–2015. Cuatro páginas con drill-down hasta nivel tienda.

---

## 2. Problema

| Síntoma | Impacto |
|---------|---------|
| Reportería en QlikView legacy | Costos de licencia, skill escaso |
| Sin acceso móvil nativo | Gerentes de tienda no acceden en campo |
| Dificultad para hacer drill-down rápido | Tiempo de análisis elevado en reuniones regionales |
| Sin integración con Microsoft 365 | Doble login, sin Teams/Power Apps |

---

## 3. Objetivos y métricas de éxito

| Objetivo | Métrica |
|----------|---------|
| Replicar los 3 escenarios QlikView en Power BI | Todos los KPIs del QlikView disponibles en PBI |
| Modelo semántico BPA-compliant | 0 errores de severidad 3, 0 warnings severidad 2 |
| Tiempo de carga < 5s | VertiPaq / Server Timings en DAX Studio |
| Informe publicable en Power BI Service | Funciona con licencia Pro |

---

## 4. Usuarios

| Perfil | Cantidad | Acceso | Necesidad |
|--------|----------|--------|-----------|
| Ejecutivos | ~5 | Global | Tendencias, ranking Top/Bottom |
| Directores Regionales | ~10 | Por región | Comparación distritos, alerta roja |
| Gerentes de Distrito | ~30 | Por distrito | Tiendas bajo benchmark |
| Gerentes de Tienda | ~468 | Por tienda | Detalle operativo |

---

## 5. Alcance funcional

### Página 1 — Executive Dashboard

| Requerimiento | Prioridad |
|---------------|-----------|
| KPI cards: Ventas totales, Ventas YoY %, Cumplimiento presupuesto %, Puntaje satisfacción | Must |
| Tendencia mensual de ventas (línea) | Must |
| Tabla Top 5 y Bottom 5 tiendas por ventas | Must |
| Indicadores Fresh Food: APSD vs objetivo, YoY % | Must |
| Scorecard por región con semáforo | Should |
| Filtros: Año, Mes | Must |

### Página 2 — Sales Analysis

| Requerimiento | Prioridad |
|---------------|-----------|
| Tendencia ventas vs presupuesto por mes (línea + área) | Must |
| Comparación YoY por región (barras) | Must |
| Variación presupuesto: barras positivas/negativas | Must |
| Tabla detallada por Region > District > Store | Must |
| Filtros: Año, Mes, Región, Distrito | Must |
| Drill-down Región → Distrito → Tienda | Must |

### Página 3 — Store Performance (Mapa)

| Requerimiento | Prioridad |
|---------------|-----------|
| Mapa geográfico: tamaño burbuja = ventas, color = % presupuesto | Must |
| Tabla detallada de tiendas con % presupuesto y semáforo | Must |
| Filtro slicer: mostrar solo tiendas > X% presupuesto (`_Porcentaje`) | Should |
| Filtro toggle: incluir tiendas >100% (`_FiltroUmbral`) | Should |
| Filtros: Año, Mes, Región, País | Must |

### Página 4 — Customer Insights

| Requerimiento | Prioridad |
|---------------|-----------|
| Tendencia mensual de puntaje satisfacción vs objetivo 85% | Must |
| Análisis por Foco de Evaluación (Limpieza, Servicio, Infraestructura, etc.) | Must |
| Variación vs objetivo por área | Must |
| Detalle por medición (pregunta de encuesta) | Should |
| Filtros: Año, Mes, Región, Distrito | Must |

---

## 6. Fuera de alcance

- Row-Level Security (RLS) por usuario
- Refresco automático en Power BI Service
- Datos de producción reales
- Páginas adicionales (RRHH, Inventario, etc.)
- Export a PDF automatizado

---

## 7. Requerimientos de datos

### 7.1 Fuentes

Ver `Context.md` — sección Fuentes de datos.

### 7.2 Modelo de datos objetivo

Ver `Context.md` — sección Modelo conceptual.

### 7.3 Medidas DAX requeridas

#### Desempeño \ Real
| Medida | Cálculo | Formato |
|--------|---------|---------|
| Ventas totales | `SUM(DesempeñoTiendas[Actual])` | `$#,##0` |
| Ventas YTD | `TOTALYTD([Ventas totales], Calendario[Fecha])` | `$#,##0` |
| Ventas año anterior | `CALCULATE([Ventas totales], SAMEPERIODLASTYEAR(Calendario[Fecha]))` | `$#,##0` |
| Ventas YoY % | `DIVIDE([Ventas totales] - [Ventas año anterior], [Ventas año anterior])` | `0.0%` |

#### Desempeño \ Presupuesto
| Medida | Cálculo | Formato |
|--------|---------|---------|
| Presupuesto | `SUM(DesempeñoTiendas[Budget])` | `$#,##0` |
| Presupuesto YTD | `TOTALYTD([Presupuesto], Calendario[Fecha])` | `$#,##0` |
| Variación presupuesto | `[Ventas totales] - [Presupuesto]` | `$#,##0` |
| Cumplimiento presupuesto % | `DIVIDE([Ventas totales], [Presupuesto])` | `0.0%` |

#### Frescos \ Ventas
| Medida | Cálculo | Formato |
|--------|---------|---------|
| Ventas frescos | `SUM(VentasFrescos[Sales])` | `$#,##0` |
| Ventas frescos YTD | `TOTALYTD([Ventas frescos], Calendario[Fecha])` | `$#,##0` |
| Ventas frescos LY | `CALCULATE([Ventas frescos], SAMEPERIODLASTYEAR(Calendario[Fecha]))` | `$#,##0` |
| Ventas frescos YoY % | `DIVIDE([Ventas frescos] - [Ventas frescos LY], [Ventas frescos LY])` | `0.0%` |
| Ventas frescos misma tienda | `CALCULATE([Ventas frescos], VentasFrescos[Same_Store] = "Yes")` | `$#,##0` |

#### Frescos \ Objetivos
| Medida | Cálculo | Formato |
|--------|---------|---------|
| APSD frescos | `DIVIDE([Ventas frescos misma tienda], DISTINCTCOUNT(VentasFrescos[Store]) * [_Días en período])` | `$#,##0.00` |
| Objetivo APSD | `600` | `$#,##0` |
| APSD vs objetivo % | `DIVIDE([APSD frescos], [Objetivo APSD])` | `0.0%` |
| Mix frescos % | `DIVIDE([Ventas frescos], [Ventas totales])` | `0.0%` |

#### Satisfacción \ Puntajes
| Medida | Cálculo | Formato |
|--------|---------|---------|
| Puntaje satisfacción | `DIVIDE(SUM(SatisfacciónClientes[Score]), SUM(SatisfacciónClientes[_AnswerCount]))` | `0.0%` |
| Objetivo satisfacción | `0.85` | `0.0%` |
| Variación satisfacción | `[Puntaje satisfacción] - [Objetivo satisfacción]` | `0.0%` |
| Satisfacción vs objetivo % | `DIVIDE([Puntaje satisfacción], [Objetivo satisfacción])` | `0.0%` |

#### Rankings
| Medida | Cálculo | Formato |
|--------|---------|---------|
| Ranking ventas (desc) | `RANKX(ALL(Tiendas[IdTienda]), [Ventas totales], , DESC, DENSE)` | `0` |
| Ranking ventas (asc) | `RANKX(ALL(Tiendas[IdTienda]), [Ventas totales], , ASC, DENSE)` | `0` |

#### _Auxiliares
| Medida | Cálculo | Formato |
|--------|---------|---------|
| _Días en período | `COUNTROWS(VALUES(Calendario[Fecha]))` | `#,##0` |
| _Tiendas con datos | `DISTINCTCOUNT(DesempeñoTiendas[Store])` | `#,##0` |
| _Tiendas bajo presupuesto | `COUNTROWS(FILTER(ALL(Tiendas[IdTienda]), [Cumplimiento presupuesto %] < 1))` | `#,##0` |
| _% Tiendas bajo presupuesto | `DIVIDE([_Tiendas bajo presupuesto], [_Tiendas con datos])` | `0.0%` |

#### KPI — Semáforos
| Medida | Umbrales (desde QlikView) |
|--------|--------------------------|
| _Semáforo ventas | Verde ≥ 85%, Amarillo 70–85%, Rojo < 70% |
| _Semáforo satisfacción | Verde ≥ 90%, Amarillo 75–90%, Rojo < 75% |
| _Semáforo frescos | Verde ≥ 85% APSD, Amarillo 70–85%, Rojo < 70% |

---

## 8. Requerimientos no funcionales

| Requerimiento | Especificación |
|---------------|---------------|
| Locale | es-CL (España–Chile) |
| Moneda | USD — formato `$#,##0` |
| Rendimiento | < 5s tiempo de carga con datos full |
| Modo | Import (no DirectQuery) |
| Licencia | Pro — publicación en workspace estándar |
| Fechas automáticas | Deshabilitadas (usar `Calendario` propio) |

---

## 9. Diseño visual

| Elemento | Referencia |
|----------|------------|
| Tema | Tema Power BI estándar (demo) |
| Semáforo ventas | Verde ≥ 85%, Amarillo 70–85%, Rojo < 70% |
| Semáforo satisfacción | Verde ≥ 90%, Amarillo 75–90%, Rojo < 75% |
| Semáforo frescos | Verde ≥ 85%, Amarillo 70–85%, Rojo < 70% |
| Mapa | Visual de mapa nativo Power BI (lat/long via UbicacionesGeográficas) |

---

## 10. Supuestos

- Los datos CSV son estáticos (demo) — no hay ETL incremental
- El objetivo APSD de $600/tienda/día es fijo para todo el período
- El objetivo de satisfacción (85%) aplica uniformemente a todos los focos
- Sin RLS en el demo
- Locale es-CL es estándar del repositorio, aunque la moneda es USD

---

## 11. Preguntas abiertas

Ver `Consultas_al_Cliente.md` para detalle.

| # | Pregunta | Estado |
|---|----------|--------|
| 1 | ¿Objetivo APSD paramétrico o fijo? | Pendiente |
| 2 | ¿Objetivo satisfacción uniforme por foco? | Pendiente |
| 3 | ¿`_FiltroUmbral` como slicer visual o filtro de medida? | Pendiente |
| 4 | ¿Mover CSVs a `03_Desarrollo/Datos/`? | Pendiente |
| 5 | ¿Migrar a PBIR? | Pendiente |

---

## 12. Dependencias y riesgos

| Riesgo | Prob | Impacto | Mitigación |
|--------|------|---------|------------|
| Rango fechas Calendario incorrecto (2013-2014 vs 2014-2015) | Alta | Alto | Corregir Power Query antes de crear medidas time intelligence |
| LinkTable en el modelo causa relaciones ambiguas | Media | Alto | Eliminar la tabla antes de crear relaciones estrella |
| Workaround `ReplaceValue(".",",")` frágil en Percent/StoreGeoLocations | Media | Medio | Reemplazar por tipado nativo es-CL en Power Query |

---

## 13. Historial de cambios

| Versión | Fecha | Cambio |
|---------|-------|--------|
| 1.0 | 2026-04-05 | Versión inicial — sintetizado del FDD, TDD y Variables QV |
