---
title: Análisis Exploratorio de Datos
---

```js
import * as Plot from "npm:@observablehq/plot";
import * as d3 from "npm:d3";

// Access rough.js loaded from CDN
const rough = window.rough;

const coloresTemporada = d3.scaleOrdinal()
  .domain(["Seca", "Lluviosa"])
  .range(["#f28e2b", "#4e79a7"]);

const coloresZonas = d3.scaleOrdinal()
  .domain(["Centro", "Noreste", "Noroeste", "Sureste", "Suroeste"])
  .range(["#4e79a7", "#59a14f", "#f28e2b", "#e15759", "#b07aa1"]);

const coloresRiesgo = d3.scaleOrdinal()
  .domain(["Buena", "Regular", "Mala"])
  .range(["#59a14f", "#f28e2b", "#e15759"]);

const stats = [
  {c:"O₃", media:29.81, mediana:21.0, de:27.46, p5:3.0, p95:98.0, cv:92.1, u:"ppb"},
  {c:"PM₂.₅", media:63.39, mediana:64.0, de:14.92, p5:36.0, p95:87.0, cv:23.5, u:"µg/m³"},
  {c:"PM₁₀", media:56.88, mediana:52.0, de:25.15, p5:23.0, p95:103.0, cv:44.2, u:"µg/m³"},
  {c:"NO₂", media:13.58, mediana:13.0, de:6.24, p5:5.0, p95:25.0, cv:46.0, u:"ppb"},
  {c:"CO", media:5.13, mediana:5.0, de:2.59, p5:2.0, p95:10.0, cv:50.4, u:"ppm"},
  {c:"SO₂", media:7.51, mediana:6.0, de:6.83, p5:2.0, p95:20.0, cv:91.0, u:"ppb"}
];

const boxO3 = [
  {zona:"Centro", temp:"Seca", med:19, q1:5, q3:41, lo:0, hi:80},
  {zona:"Centro", temp:"Lluviosa", med:16, q1:4, q3:36, lo:0, hi:72},
  {zona:"Noreste", temp:"Seca", med:20, q1:6, q3:43, lo:0, hi:82},
  {zona:"Noreste", temp:"Lluviosa", med:18, q1:5, q3:38, lo:0, hi:76},
  {zona:"Noroeste", temp:"Seca", med:18, q1:5, q3:40, lo:0, hi:78},
  {zona:"Noroeste", temp:"Lluviosa", med:16, q1:4, q3:35, lo:0, hi:70},
  {zona:"Sureste", temp:"Seca", med:22, q1:7, q3:47, lo:0, hi:90},
  {zona:"Sureste", temp:"Lluviosa", med:19, q1:5, q3:42, lo:0, hi:84},
  {zona:"Suroeste", temp:"Seca", med:27, q1:9, q3:54, lo:0, hi:105},
  {zona:"Suroeste", temp:"Lluviosa", med:23, q1:7, q3:49, lo:0, hi:98}
];

const boxPM = [
  {zona:"Centro", temp:"Seca", med:65, q1:52, q3:77, lo:30, hi:95},
  {zona:"Centro", temp:"Lluviosa", med:62, q1:48, q3:74, lo:28, hi:92},
  {zona:"Noreste", temp:"Seca", med:63, q1:50, q3:75, lo:28, hi:93},
  {zona:"Noreste", temp:"Lluviosa", med:60, q1:46, q3:72, lo:26, hi:88},
  {zona:"Noroeste", temp:"Seca", med:66, q1:53, q3:78, lo:30, hi:96},
  {zona:"Noroeste", temp:"Lluviosa", med:63, q1:49, q3:75, lo:28, hi:92},
  {zona:"Sureste", temp:"Seca", med:66, q1:53, q3:79, lo:31, hi:97},
  {zona:"Sureste", temp:"Lluviosa", med:64, q1:50, q3:76, lo:29, hi:94},
  {zona:"Suroeste", temp:"Seca", med:58, q1:46, q3:70, lo:25, hi:88},
  {zona:"Suroeste", temp:"Lluviosa", med:56, q1:43, q3:68, lo:23, hi:84}
];

const corrMatrix = [
  ["O₃","O₃",1.00],["O₃","PM₂.₅",-0.12],["O₃","PM₁₀",-0.08],["O₃","NO₂",-0.30],["O₃","CO",-0.25],["O₃","SO₂",-0.05],
  ["PM₂.₅","O₃",-0.12],["PM₂.₅","PM₂.₅",1.00],["PM₂.₅","PM₁₀",0.71],["PM₂.₅","NO₂",0.38],["PM₂.₅","CO",0.42],["PM₂.₅","SO₂",0.19],
  ["PM₁₀","O₃",-0.08],["PM₁₀","PM₂.₅",0.71],["PM₁₀","PM₁₀",1.00],["PM₁₀","NO₂",0.31],["PM₁₀","CO",0.35],["PM₁₀","SO₂",0.22],
  ["NO₂","O₃",-0.30],["NO₂","PM₂.₅",0.38],["NO₂","PM₁₀",0.31],["NO₂","NO₂",1.00],["NO₂","CO",0.58],["NO₂","SO₂",0.28],
  ["CO","O₃",-0.25],["CO","PM₂.₅",0.42],["CO","PM₁₀",0.35],["CO","NO₂",0.58],["CO","CO",1.00],["CO","SO₂",0.33],
  ["SO₂","O₃",-0.05],["SO₂","PM₂.₅",0.19],["SO₂","PM₁₀",0.22],["SO₂","NO₂",0.28],["SO₂","CO",0.33],["SO₂","SO₂",1.00]
];

const zonaData = [
  {zona:"Centro", O3:27.13, PM25:64.59},
  {zona:"Noreste", O3:28.55, PM25:62.63},
  {zona:"Noroeste", O3:26.32, PM25:65.70},
  {zona:"Sureste", O3:31.23, PM25:65.96},
  {zona:"Suroeste", O3:35.83, PM25:58.06}
];

const riesgo = [
  {nivel:"Buena", n:37682},
  {nivel:"Regular", n:3713},
  {nivel:"Mala", n:2365}
];
```

# Análisis exploratorio de datos

Se analizaron 43,800 registros horarios de 5 zonas geográficas de la ZMVM durante 2022.

## Estadística descriptiva

| Contaminante | Media | Mediana | D.E. | P5 | P95 | CV (%) | Unidad |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| O₃ | 29.81 | 21.0 | 27.46 | 3.0 | 98.0 | 92.1 | ppb |
| PM₂.₅ | 63.39 | 64.0 | 14.92 | 36.0 | 87.0 | 23.5 | µg/m³ |
| PM₁₀ | 56.88 | 52.0 | 25.15 | 23.0 | 103.0 | 44.2 | µg/m³ |
| NO₂ | 13.58 | 13.0 | 6.24 | 5.0 | 25.0 | 46.0 | ppb |
| CO | 5.13 | 5.0 | 2.59 | 2.0 | 10.0 | 50.4 | ppm |
| SO₂ | 7.51 | 6.0 | 6.83 | 2.0 | 20.0 | 91.0 | ppb |

## O₃ por zona y temporada

```js
Plot.plot({
  title: "O₃ por zona y temporada",
  width: 720,
  height: 360,
  rough: {},
  marginLeft: 90,
  x: {label: "O₃ (ppb)"},
  y: {label: null},
  color: {legend: true, domain: ["Seca", "Lluviosa"], range: ["#f28e2b", "#4e79a7"]},
  marks: [
    Plot.ruleX([0]),
    Plot.ruleX(boxO3, {x1: "lo", x2: "hi", y: d => d.zona + " · " + d.temp, stroke: d => coloresTemporada(d.temp), strokeOpacity: 0.5}),
    Plot.barX(boxO3, {x1: "q1", x2: "q3", y: d => d.zona + " · " + d.temp, fill: d => coloresTemporada(d.temp), fillOpacity: 0.7, stroke: "white", strokeWidth: 1}),
    Plot.tickX(boxO3, {x: "med", y: d => d.zona + " · " + d.temp, stroke: d => coloresTemporada(d.temp), strokeWidth: 2})
  ]
})
```

## PM₂.₅ por zona y temporada

```js
Plot.plot({
  title: "PM₂.₅ por zona y temporada",
  width: 720,
  height: 360,
  rough: {},
  marginLeft: 90,
  x: {label: "PM₂.₅ (µg/m³)"},
  y: {label: null},
  color: {legend: true, domain: ["Seca", "Lluviosa"], range: ["#f28e2b", "#4e79a7"]},
  marks: [
    Plot.ruleX([0]),
    Plot.ruleX(boxPM, {x1: "lo", x2: "hi", y: d => d.zona + " · " + d.temp, stroke: d => coloresTemporada(d.temp), strokeOpacity: 0.5}),
    Plot.barX(boxPM, {x1: "q1", x2: "q3", y: d => d.zona + " · " + d.temp, fill: d => coloresTemporada(d.temp), fillOpacity: 0.7, stroke: "white", strokeWidth: 1}),
    Plot.tickX(boxPM, {x: "med", y: d => d.zona + " · " + d.temp, stroke: d => coloresTemporada(d.temp), strokeWidth: 2})
  ]
})
```

## Correlaciones entre contaminantes

```js
Plot.plot({
  title: "Correlaciones de Pearson",
  width: 500,
  height: 460,
  rough: {},
  marginLeft: 60,
  marginBottom: 60,
  color: {scheme: "RdBu", domain: [-1, 1], legend: true},
  marks: [
    Plot.cell(corrMatrix, {x: d => d[1], y: d => d[0], fill: d => d[2]}),
    Plot.text(corrMatrix, {x: d => d[1], y: d => d[0], text: d => d[2].toFixed(2)})
  ]
})
```

## Promedios por zona

```js
Plot.plot({
  title: "O₃ promedio por zona",
  width: 600,
  height: 300,
  rough: {},
  x: {label: null},
  y: {label: "O₃ promedio (ppb)"},
  color: {legend: true},
  marks: [
    Plot.barY(zonaData, {x: "zona", y: "O3", fill: d => coloresZonas(d.zona), stroke: "white", strokeWidth: 1.5}),
    Plot.text(zonaData, {x: "zona", y: "O3", text: d => d.O3.toFixed(2), dy: -10, fontSize: 11, fontWeight: "bold"})
  ]
})
```

```js
Plot.plot({
  title: "PM₂.₅ promedio por zona",
  width: 600,
  height: 300,
  rough: {},
  x: {label: null},
  y: {label: "PM₂.₅ promedio (µg/m³)"},
  color: {legend: true},
  marks: [
    Plot.barY(zonaData, {x: "zona", y: "PM25", fill: d => coloresZonas(d.zona), stroke: "white", strokeWidth: 1.5}),
    Plot.text(zonaData, {x: "zona", y: "PM25", text: d => d.PM25.toFixed(2), dy: -10, fontSize: 11, fontWeight: "bold"})
  ]
})
```

## Distribución del nivel de riesgo

```js
Plot.plot({
  title: "Nivel de riesgo",
  width: 560,
  height: 260,
  rough: {},
  x: {label: null},
  y: {label: "Número de observaciones"},
  color: {legend: true},
  marks: [
    Plot.barY(riesgo, {x: "nivel", y: "n", fill: d => coloresRiesgo(d.nivel), stroke: "white", strokeWidth: 1.5}),
    Plot.text(riesgo, {x: "nivel", y: "n", text: d => d.n.toLocaleString("en-US"), dy: -10, fontSize: 11, fontWeight: "bold"})
  ]
})
```
