# Consultas al Cliente — Retail Store Performance

> Este es un proyecto demo sin cliente real. Las preguntas abiertas son técnicas o de diseño.

| # | Pregunta | Contexto / Por qué importa | Responsable | Estado |
|---|----------|---------------------------|-------------|--------|
| 1 | ¿El objetivo APSD de $600/tienda/día es fijo o debe ser paramétrico? | Está hardcoded en QlikView — si varía por región o período, conviene un parámetro What-If | Diseño | Pendiente |
| 2 | ¿El objetivo de satisfacción (85%) aplica igual para todas las áreas de foco? | QlikView usa 85% para GEC general; podría variar por foco (Limpieza, Servicio, etc.) | Diseño | Pendiente |
| 3 | ¿La tabla `_FiltroUmbral` (Include100) se usa como slicer visual o como filtro de medida? | Determina si necesita conexión a una medida o solo es un parámetro de página | Técnico | Pendiente |
| 4 | ¿Los CSVs se moverán a `03_Desarrollo/Datos/`? | Requiere actualizar `prmOrigenDatos` en Power Query | Técnico | Pendiente |
| 5 | ¿Se migra el .pbix a formato PBIR (.pbip)? | Permite versionado en Git y edición de visuals con herramientas | Técnico | Pendiente |
