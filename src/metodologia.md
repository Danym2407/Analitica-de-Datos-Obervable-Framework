---
title: Metodología
---

```js
import * as Plot from "npm:@observablehq/plot";

const pipeline = [
  {paso: "Fuente oficial", orden: 1, color: "#4e79a7"},
  {paso: "Limpieza", orden: 2, color: "#59a14f"},
  {paso: "Formato largo", orden: 3, color: "#f28e2b"},
  {paso: "EDA", orden: 4, color: "#e15759"},
  {paso: "ANOVA", orden: 5, color: "#b07aa1"},
  {paso: "Modelos ML", orden: 6, color: "#76b7b2"},
  {paso: "Clustering", orden: 7, color: "#edc949"}
];

const volumen = [
  {etapa: "Crudo", registros: 8760, color: "#4e79a7"},
  {etapa: "Formato largo", registros: 43800, color: "#59a14f"},
  {etapa: "Entrenamiento", registros: 35040, color: "#f28e2b"},
  {etapa: "Prueba", registros: 8760, color: "#e15759"}
];
```

# Metodología

## Fuente de datos

Se usaron datos oficiales de la red RAMA y el catálogo de estaciones para 2022.

- 8,760 horas de monitoreo.
- 5 zonas geográficas.
- 6 contaminantes: O3, PM2.5, PM10, NO2, CO y SO2.
- 1.7% de valores faltantes.

## Procedimiento general

1. Lectura del archivo oficial.
2. Limpieza de fechas, tipos y faltantes.
3. Transformación de formato ancho a formato largo.
4. Cálculo de variables derivadas: mes, temporada y periodo del día.
5. Análisis exploratorio.
6. ANOVA de dos factores.
7. Modelos de clasificación y clustering.

## Pipeline

```js
Plot.plot({
  title: "Pipeline del análisis",
  subtitle: "Secuencia de siete pasos desde la fuente oficial hasta el agrupamiento espacial",
  width: 760,
  height: 240,
  marginLeft: 40,
  marginRight: 40,
  x: {label: "Orden del proceso", domain: [0.5, 7.5], ticks: 7},
  y: {label: null, axis: null, domain: [0, 1]},
  marks: [
    Plot.ruleX(pipeline, {x: "orden", y1: 0.44, y2: 0.56, stroke: "#cfcfcf"}),
    Plot.dot(pipeline, {x: "orden", y: () => 0.5, r: 11, fill: "color", stroke: "white", strokeWidth: 2}),
    Plot.text(pipeline, {x: "orden", y: () => 0.5, text: d => String(d.orden), fill: "white", fontWeight: 700}),
    Plot.text(pipeline, {x: "orden", y: () => 0.72, text: "paso", lineWidth: 12, fontSize: 11})
  ]
})
```

## Volumen de datos

```js
Plot.plot({
  title: "Registros por etapa",
  width: 620,
  height: 280,
  x: {label: "Registros"},
  y: {label: null},
  marks: [
    Plot.barX(volumen, {x: "registros", y: "etapa", fill: "color"}),
    Plot.text(volumen, {x: "registros", y: "etapa", text: d => d.registros.toLocaleString("en-US"), dx: 8, textAnchor: "start"})
  ]
})
```

## Decisiones importantes

- La imputación se hizo por grupo zona × periodo del día.
- O3 se excluyó de los predictores en clasificación para evitar data leakage.
- PCA y clustering se aplicaron sobre promedios zonales para resumir perfiles espaciales.

## Fuente consultada

http://datosabiertos.aire.cdmx.gob.mx:8080/Opendata/IndiceCalidadAire/indice_2022.csv
