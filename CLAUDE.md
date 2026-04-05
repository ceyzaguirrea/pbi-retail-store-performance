# Directrices de desarrollo — Retail Store Performance
**Tipo:** Demo / Migración QlikView → Power BI

> Este archivo es leído automáticamente por Claude Code al trabajar en este proyecto.
> Toda regla aquí definida complementa el CLAUDE.md global del repositorio.

---

## Informe activo

```
Nombre:  Retail Store Performance
Formato: PBIX (migración a PBIR pendiente)
Ruta:    Retail Store Performance.pbix
```

Comando de conexión MCP:
```
Connect to 'Retail Store Performance' in Power BI Desktop
```

> Al migrar a PBIR, el archivo .pbix pasará a `04_Entregables/`.

---

## 0. Checklist de inicio de sesión

```
[ ] 1. Leer este CLAUDE.md completo
[ ] 2. Leer D:\ProyectosGIT\PowerPlatform\CLAUDE.md (convenciones globales)
[ ] 3. Identificar los skills relevantes:
        • Modelo / DAX              → semantic-models / tabular-editor
        • Power Query / ETL        → semantic-models:power-query
        • Renombrar tablas         → semantic-models:standardize-naming-conventions
        • Scripts masivos          → tabular-editor:c-sharp-scripting
        • Validar BPA              → tabular-editor:bpa-rules
        • Auditoría completa       → semantic-models:review-semantic-model
        • Informe / PBIR           → pbip:pbir-format
[ ] 4. Verificar que Power BI Desktop está abierto con el archivo
[ ] 5. Antes de implementar: validar contra
        D:\ProyectosGIT\PowerPlatform\standards\PowerBI\BPARules_CL.json
```

---

## 1. Estándares BPA

```
D:/ProyectosGIT/PowerPlatform/standards/PowerBI/BPARules_CL.json
```

---

## 2. Estructura del modelo

### Tabla de medidas
Todas las medidas van en `Medidas`. Creada con "Enter data" → nombre `Medidas` → eliminar `Column1` después de crear la primera medida.

### Display Folders
```
Medidas/
├── _Auxiliares
├── Desempeño\Real
├── Desempeño\Presupuesto
├── Frescos\Ventas
├── Frescos\Objetivos
├── Satisfacción\Puntajes
├── Rankings
└── KPI
```

### Tabla de tiempo
Siempre se llama `Calendario`. Generada en Power Query, rango 2014-01-01 a 2015-12-31.
Columna clave: `Fecha` (tipo date). Marcada como tabla de fechas.

---

## 3. Tablas del modelo

| Tabla | Tipo | Fuente CSV | Granularidad |
|-------|------|------------|--------------|
| `Calendario` | Tiempo | Power Query (generada) | 1 fila por día |
| `Medidas` | Técnica | "Enter data" (sin columnas) | — |
| `Tiendas` | Dimensión | Stores.csv + StoreLocations.csv | 1 fila por tienda |
| `Categorías` | Dimensión | Category.csv | 1 fila por categoría |
| `PreguntasEncuesta` | Dimensión | SurveyCategory.csv | 1 fila por medición |
| `UbicacionesGeográficas` | Dimensión | StoreGeoLocations.csv | 1 fila por geocódigo |
| `DesempeñoTiendas` | Hechos | Earnings.csv + EarningsBudget.csv | 1 fila por Fecha+Tienda |
| `VentasFrescos` | Hechos | FreshFoodSales.csv | 1 fila por Fecha+Tienda+Categoría |
| `SatisfacciónClientes` | Hechos | CustomerSatisfaction.csv | 1 fila por Fecha+Tienda+Medición |
| `_FiltroUmbral` | Técnica | Include100.csv | Slicer binario |
| `_Porcentaje` | Técnica | Percent.csv | Slicer de porcentaje |

---

## 4. Fuentes de datos

| Fuente | Tipo | Ruta actual | Tablas que alimenta |
|--------|------|-------------|---------------------|
| Stores.csv | CSV | `[prmOrigenDatos]/Retail Store Performance/` | Tiendas |
| StoreLocations.csv | CSV | `[prmOrigenDatos]/Retail Store Performance/` | Tiendas (JOIN) |
| StoreGeoLocations.csv | CSV | `[prmOrigenDatos]/Retail Store Performance/` | UbicacionesGeográficas |
| Category.csv | CSV | `[prmOrigenDatos]/Retail Store Performance/` | Categorías |
| SurveyCategory.csv | CSV | `[prmOrigenDatos]/Retail Store Performance/` | PreguntasEncuesta |
| Earnings.csv | CSV | `[prmOrigenDatos]/Retail Store Performance/` | DesempeñoTiendas |
| EarningsBudget.csv | CSV | `[prmOrigenDatos]/Retail Store Performance/` | DesempeñoTiendas (JOIN) |
| FreshFoodSales.csv | CSV | `[prmOrigenDatos]/Retail Store Performance/` | VentasFrescos |
| CustomerSatisfaction.csv | CSV | `[prmOrigenDatos]/Retail Store Performance/` | SatisfacciónClientes |
| Include100.csv | CSV | `[prmOrigenDatos]/Retail Store Performance/` | _FiltroUmbral |
| Percent.csv | CSV | `[prmOrigenDatos]/Retail Store Performance/` | _Porcentaje |

> **Nota:** Los CSVs están en la raíz del proyecto. Mover a `03_Desarrollo/Datos/` requiere actualizar
> `prmOrigenDatos` en Power Query o ajustar las rutas de carga.

---

## 5. Convenciones específicas del proyecto

- **Moneda:** USD (demo internacional) — formatear con `$#,##0`, no CLP
- **Rango de fechas:** 2014-01-01 a 2015-12-31
- **Locale:** es-CL configurado en el informe (herencia del repositorio)
- **LinkTable eliminada:** Bridge de QlikView innecesario en estrella Power BI
- **Columnas FK:** ocultas en las 3 tablas de hechos (`Store`, `Date`, `DateStoreKey`, etc.)
- **Objetivo APSD:** $600/tienda/día (hardcoded desde QlikView — revisar si cambia)
- **Objetivo satisfacción:** 85% (0.85) mensual/YTD

## 6. Flujo de trabajo con herramientas

| Tarea | Herramienta preferida |
|-------|----------------------|
| Renombrar tablas / columnas masivamente | `semantic-models:standardize-naming-conventions` |
| Crear medidas en batch | `tabular-editor:c-sharp-scripting` |
| Crear/modificar medidas individuales | MCP `measure_operations` |
| Validar BPA | `tabular-editor:bpa-rules` + `te2-cli` |
| Auditar modelo completo | `semantic-models:review-semantic-model` |
| Editar Power Query | `semantic-models:power-query` |
| Validar PBIP/TMDL (cuando migre) | `pbip:pbip-validator` agent |
| Editar visuals JSON | `pbip:pbir-format` |
| Conectar a PBI Desktop vía TOM | `pbi-desktop:connect-pbid` |
| Capturar queries de visuals | `pbi-desktop:query-listener` agent |
