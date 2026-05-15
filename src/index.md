---
title: Análisis y Predicción de la Calidad del Aire — ZMVM
toc: false
---

```js
import * as Plot from "npm:@observablehq/plot";
import * as d3 from "npm:d3";

// Access rough.js loaded from CDN
const rough = window.rough;

const zonas = [
  {zona: "Centro", o3: 27.13, pm25: 64.59, no2: 15.46, color: "#4e79a7"},
  {zona: "Noreste", o3: 28.55, pm25: 62.63, no2: 12.82, color: "#59a14f"},
  {zona: "Noroeste", o3: 26.32, pm25: 65.70, no2: 14.86, color: "#f28e2b"},
  {zona: "Sureste", o3: 31.23, pm25: 65.96, no2: 13.26, color: "#e15759"},
  {zona: "Suroeste", o3: 35.83, pm25: 58.06, no2: 11.51, color: "#b07aa1"}
];

const temporadas = [
  {temporada: "Seca", o3: 31.1, color: "#f28e2b"},
  {temporada: "Lluviosa", o3: 28.4, color: "#4e79a7"}
];

const coloresZonas = d3.scaleOrdinal()
  .domain(["Centro", "Noreste", "Noroeste", "Sureste", "Suroeste"])
  .range(["#4e79a7", "#59a14f", "#f28e2b", "#e15759", "#b07aa1"]);

const coloresTemporada = d3.scaleOrdinal()
  .domain(["Seca", "Lluviosa"])
  .range(["#f28e2b", "#4e79a7"]);
```

# Calidad del aire en la ZMVM

> El proyecto busca responder tres preguntas: si el ozono cambia significativamente entre zonas, si la temporada modifica ese comportamiento y si el nivel de riesgo puede anticiparse a partir del resto de contaminantes.

## Resumen rápido

| Indicador | Valor |
| --- | ---: |
| Registros analizados | 43,800 |
| Zonas | 5 |
| Contaminantes | 6 |
| Periodo | 2022 |
| Modelos | ANOVA, RF, LR, PCA y K-Means |

## Panorama por zona

```js
Plot.plot({
  title: "O3 frente a PM2.5 por zona",
  width: 700,
  height: 420,
  x: {label: "PM2.5 promedio (ug/m3)"},
  y: {label: "O3 promedio (ppb)"},
  rough: {},
  color: {legend: true},
  marks: [
    Plot.gridX({stroke: "#d9d9d9"}),
    Plot.gridY({stroke: "#d9d9d9"}),
    Plot.dot(zonas, {x: "pm25", y: "o3", r: d => d.no2 * 3, fill: "color", stroke: "white", strokeWidth: 2, tip: true}),
    Plot.text(zonas, {x: "pm25", y: "o3", text: "zona", dy: -12, fill: "color", fontSize: 11, fontWeight: "bold"})
  ]
})
```

> El Suroeste destaca por concentrar el mayor O3 promedio, mientras que otras zonas concentran niveles más altos de partículas. Esa diferencia sugiere perfiles atmosféricos distintos dentro de la misma cuenca.

## Cambio estacional

```js
Plot.plot({
  title: "O3 medio por temporada",
  width: 520,
  height: 280,
  y: {label: "O3 medio (ppb)"},
  rough: {},
  color: {legend: true},
  marks: [
    Plot.barY(temporadas, {x: "temporada", y: "o3", fill: "color", stroke: "white", strokeWidth: 1.5}),
    Plot.text(temporadas, {x: "temporada", y: "o3", text: d => d.o3.toFixed(1), dy: -10, fontSize: 12, fontWeight: "bold"})
  ]
})
```

## Recorrido sugerido

1. [Metodología](/metodologia): fuente de datos, limpieza y transformación.
2. [Análisis exploratorio](/eda): distribuciones, correlaciones y diferencias iniciales.
3. [ANOVA y estadística](/anova): pruebas formales e interacción entre factores.
4. [Modelos de clasificación](/modelos): comparación entre enfoques predictivos.
5. [Agrupamiento espacial](/clustering): PCA y perfiles zonales.
6. [Conclusiones](/conclusiones): síntesis, límites y trabajo futuro.
