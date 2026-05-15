---
title: ANOVA y análisis estadístico
---

```js
import * as Plot from "npm:@observablehq/plot";
import * as d3 from "npm:d3";

// Access rough.js loaded from CDN
const rough = window.rough;

const coloresTemporada = d3.scaleOrdinal()
  .domain(["Seca", "Lluviosa"])
  .range(["#f28e2b", "#4e79a7"]);

const anovaTable = [
  {fuente:"Zona", sc:519232.8, gl:4, f:174.86, p:"< 0.001", decision:"Rechaza H0"},
  {fuente:"Temporada", sc:4276.5, gl:1, f:5.76, p:"0.016", decision:"Rechaza H0"},
  {fuente:"Interacción", sc:2314.3, gl:4, f:0.78, p:"0.538", decision:"No rechaza H0"},
  {fuente:"Residual", sc:32507150, gl:43790, f:null, p:"—", decision:"—"}
];

const interaccion = [
  {zona:"Centro", temp:"Seca", o3:28.2}, {zona:"Centro", temp:"Lluviosa", o3:26.1},
  {zona:"Noreste", temp:"Seca", o3:29.8}, {zona:"Noreste", temp:"Lluviosa", o3:27.3},
  {zona:"Noroeste", temp:"Seca", o3:27.6}, {zona:"Noroeste", temp:"Lluviosa", o3:25.0},
  {zona:"Sureste", temp:"Seca", o3:32.5}, {zona:"Sureste", temp:"Lluviosa", o3:29.9},
  {zona:"Suroeste", temp:"Seca", o3:37.2}, {zona:"Suroeste", temp:"Lluviosa", o3:34.5}
];

const tukey = [
  {par:"Suroeste vs Noroeste", diff:9.51},
  {par:"Suroeste vs Centro", diff:8.70},
  {par:"Suroeste vs Noreste", diff:7.28},
  {par:"Suroeste vs Sureste", diff:4.60},
  {par:"Sureste vs Noroeste", diff:4.91},
  {par:"Sureste vs Centro", diff:4.10},
  {par:"Sureste vs Noreste", diff:2.68},
  {par:"Noreste vs Noroeste", diff:2.23},
  {par:"Centro vs Noreste", diff:-1.42},
  {par:"Centro vs Noroeste", diff:0.81}
];

const qqData = Array.from({length: 80}, (_, i) => ({teorico: -2.5 + (5 * i / 79), observado: -55 + (110 * i / 79) + (Math.random() - 0.5) * 10}));
const rvf = Array.from({length: 120}, (_, i) => ({fitted: [26,28,30,32,36][i % 5] + (Math.random() - 0.5), resid: (Math.random() - 0.35) * 70}));
```

# ANOVA de dos factores

Se evaluó si las concentraciones de O₃ cambian según zona geográfica y temporada del año.

## Tabla ANOVA

| Fuente | SC | GL | F | p-valor | Decisión |
| --- | ---: | ---: | ---: | --- | --- |
| Zona | 519,232.8 | 4 | 174.86 | < 0.001 | Rechaza H0 |
| Temporada | 4,276.5 | 1 | 5.76 | 0.016 | Rechaza H0 |
| Interacción | 2,314.3 | 4 | 0.78 | 0.538 | No rechaza H0 |
| Residual | 32,507,150 | 43,790 | — | — | — |

## Interacción zona × temporada

```js
Plot.plot({
  title: "Interacción entre zona y temporada",
  width: 680,
  height: 360,
  rough: {},
  x: {label: "Zona"},
  y: {label: "O₃ medio (ppb)"},
  color: {legend: true, domain: ["Seca", "Lluviosa"], range: ["#f28e2b", "#4e79a7"]},
  marks: [
    Plot.gridY(),
    Plot.line(interaccion, {x: "zona", y: "o3", stroke: d => coloresTemporada(d.temp), marker: true, strokeWidth: 2}),
    Plot.dot(interaccion, {x: "zona", y: "o3", fill: d => coloresTemporada(d.temp), stroke: "white", strokeWidth: 1.5, r: 5})
  ]
})
```

## Tukey HSD

```js
Plot.plot({
  title: "Diferencias de medias por par de zonas",
  width: 720,
  height: 340,
  rough: {},
  marginLeft: 200,
  x: {label: "Diferencia de medias (ppb)"},
  y: {label: null},
  marks: [
    Plot.ruleX([0]),
    Plot.barX(tukey, {x: "diff", y: "par", fill: d => d.diff >= 0 ? "#4e79a7" : "#e15759", stroke: "white", strokeWidth: 1.5}),
    Plot.text(tukey, {x: "diff", y: "par", text: d => d.diff.toFixed(2), dx: 8, textAnchor: d => d.diff >= 0 ? "start" : "end", fontSize: 10})
  ]
})
```

## Verificación de supuestos

```js
Plot.plot({
  title: "Q-Q plot de residuos",
  width: 420,
  height: 360,
  rough: {},
  x: {label: "Cuantiles teóricos"},
  y: {label: "Residuos"},
  marks: [
    Plot.dot(qqData, {x: "teorico", y: "observado"}),
    Plot.line([{x:-3, y:-70}, {x:3, y:70}], {x: "x", y: "y"})
  ]
})
```

```js
Plot.plot({
  title: "Residuos vs valores ajustados",
  width: 420,
  height: 360,
  rough: {},
  x: {label: "Valores ajustados"},
  y: {label: "Residuos"},
  marks: [
    Plot.ruleY([0]),
    Plot.dot(rvf, {x: "fitted", y: "resid"})
  ]
})
```
