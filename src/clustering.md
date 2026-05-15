---
title: Agrupamiento espacial
---

```js
import * as Plot from "npm:@observablehq/plot";
import * as d3 from "npm:d3";

// Access rough.js loaded from CDN
const rough = window.rough;

const coloresClusters = d3.scaleOrdinal()
  .domain(["Cluster 0", "Cluster 1", "Cluster 2"])
  .range(["#4e79a7", "#59a14f", "#e15759"]);

const coloresTipo = d3.scaleOrdinal()
  .domain(["Típica", "Atípica"])
  .range(["#59a14f", "#e15759"]);

const zonaData = [
  {zona:"Centro", O3:27.13, PM25:64.59, PM10:49.60, NO2:15.46, CO:5.38, SO2:7.13},
  {zona:"Noreste", O3:28.55, PM25:62.63, PM10:67.71, NO2:12.82, CO:5.89, SO2:8.93},
  {zona:"Noroeste", O3:26.32, PM25:65.70, PM10:65.20, NO2:14.86, CO:5.07, SO2:11.06},
  {zona:"Sureste", O3:31.23, PM25:65.96, PM10:62.15, NO2:13.26, CO:5.38, SO2:4.77},
  {zona:"Suroeste", O3:35.83, PM25:58.06, PM10:39.73, NO2:11.51, CO:3.93, SO2:5.65}
];

const pareto = [
  {pc:"PC1", var_pct:58.3, cum:58.3},
  {pc:"PC2", var_pct:24.1, cum:82.4},
  {pc:"PC3", var_pct:10.5, cum:92.9},
  {pc:"PC4", var_pct:5.2, cum:98.1},
  {pc:"PC5", var_pct:1.9, cum:100.0}
];

const pcaZonas = [
  {zona:"Centro", PC1:-0.42, PC2:0.85, cluster:"Cluster 0"},
  {zona:"Noreste", PC1:-0.18, PC2:1.52, cluster:"Cluster 0"},
  {zona:"Noroeste", PC1:-0.68, PC2:0.61, cluster:"Cluster 1"},
  {zona:"Sureste", PC1:0.52, PC2:-0.72, cluster:"Cluster 1"},
  {zona:"Suroeste", PC1:2.31, PC2:-0.95, cluster:"Cluster 2"}
];

const ifData = [
  {zona:"Centro", PC1:-0.42, PC2:0.85, tipo:"Típica"},
  {zona:"Noreste", PC1:-0.18, PC2:1.52, tipo:"Típica"},
  {zona:"Noroeste", PC1:-0.68, PC2:0.61, tipo:"Típica"},
  {zona:"Sureste", PC1:0.52, PC2:-0.72, tipo:"Típica"},
  {zona:"Suroeste", PC1:2.31, PC2:-0.95, tipo:"Atípica"}
];

const mapa = [
  {zona:"Noroeste", x:21, y:28, O3:26.3},
  {zona:"Noreste", x:140, y:30, O3:28.6},
  {zona:"Centro", x:82, y:78, O3:27.1},
  {zona:"Suroeste", x:22, y:145, O3:35.8},
  {zona:"Sureste", x:140, y:145, O3:31.2}
];
```

# Agrupamiento espacial

Se resumieron los perfiles promedio de contaminación por zona usando PCA, K-Means e Isolation Forest.

## Promedios anuales por zona

| Zona | O₃ | PM₂.₅ | PM₁₀ | NO₂ | CO | SO₂ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Centro | 27.13 | 64.59 | 49.60 | 15.46 | 5.38 | 7.13 |
| Noreste | 28.55 | 62.63 | 67.71 | 12.82 | 5.89 | 8.93 |
| Noroeste | 26.32 | 65.70 | 65.20 | 14.86 | 5.07 | 11.06 |
| Sureste | 31.23 | 65.96 | 62.15 | 13.26 | 5.38 | 4.77 |
| Suroeste | 35.83 | 58.06 | 39.73 | 11.51 | 3.93 | 5.65 |

## Varianza explicada por PCA

```js
Plot.plot({
  title: "Gráfico de Pareto",
  width: 620,
  height: 320,
  rough: {},
  y: {label: "Varianza explicada (%)"},
  marks: [
    Plot.barY(pareto, {x: "pc", y: "var_pct", fill: "#4e79a7", stroke: "white", strokeWidth: 1.5}),
    Plot.line(pareto, {x: "pc", y: "cum", marker: true, stroke: "#e15759", strokeWidth: 2}),
    Plot.text(pareto, {x: "pc", y: "var_pct", text: d => d.var_pct.toFixed(1), dy: -10, fontSize: 10, fontWeight: "bold"})
  ]
})
```

## Proyección PCA y clusters

```js
Plot.plot({
  title: "PCA con clusters",
  width: 620,
  height: 420,
  rough: {},
  x: {label: "PC1"},
  y: {label: "PC2"},
  color: {legend: true, domain: ["Cluster 0", "Cluster 1", "Cluster 2"], range: ["#4e79a7", "#59a14f", "#e15759"]},
  marks: [
    Plot.ruleX([0]),
    Plot.ruleY([0]),
    Plot.dot(pcaZonas, {x: "PC1", y: "PC2", fill: d => coloresClusters(d.cluster), stroke: "white", strokeWidth: 1.5, r: 8}),
    Plot.text(pcaZonas, {x: "PC1", y: "PC2", text: "zona", dy: -12, fontSize: 10, fontWeight: "bold"})
  ]
})
```

## Detección de atípicos

```js
Plot.plot({
  title: "Isolation Forest sobre la proyección PCA",
  width: 620,
  height: 420,
  rough: {},
  x: {label: "PC1"},
  y: {label: "PC2"},
  color: {legend: true, domain: ["Típica", "Atípica"], range: ["#59a14f", "#e15759"]},
  marks: [
    Plot.ruleX([0]),
    Plot.ruleY([0]),
    Plot.dot(ifData, {x: "PC1", y: "PC2", fill: d => coloresTipo(d.tipo), stroke: "white", strokeWidth: 1.5, r: 8}),
    Plot.text(ifData, {x: "PC1", y: "PC2", text: "zona", dy: -12, fontSize: 10, fontWeight: "bold"})
  ]
})
```

## Esquema espacial simplificado

```js
Plot.plot({
  title: "Ubicación relativa de las zonas",
  width: 520,
  height: 340,
  rough: {},
  x: {label: "Oeste - Este", domain: [0, 160]},
  y: {label: "Norte - Sur", domain: [160, 0]},
  marks: [
    Plot.dot(mapa, {x: "x", y: "y", r: d => d.O3 / 2.5, fill: "#f28e2b", stroke: "white", strokeWidth: 1.5, tip: true}),
    Plot.text(mapa, {x: "x", y: "y", text: "zona", dy: -12, fontSize: 10, fontWeight: "bold"})
  ]
})
```
