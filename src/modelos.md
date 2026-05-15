---
title: Modelos de clasificación
---

```js
import * as Plot from "npm:@observablehq/plot";
import * as d3 from "npm:d3";

// Access rough.js loaded from CDN
const rough = window.rough;

const coloresClases = d3.scaleOrdinal()
  .domain(["Buena", "Regular", "Mala"])
  .range(["#59a14f", "#f28e2b", "#e15759"]);

const coloresModelos = d3.scaleOrdinal()
  .domain(["Regresión Logística", "Bosque Aleatorio"])
  .range(["#4e79a7", "#f28e2b"]);

const clases = [
  {nivel:"Buena", pct:86.1, n:37682},
  {nivel:"Regular", pct:8.5, n:3713},
  {nivel:"Mala", pct:5.4, n:2365}
];

const metricas = [
  {metrica:"Exactitud", LR:0.563, RF:0.621},
  {metrica:"F1 Macro", LR:0.370, RF:0.457},
  {metrica:"F1 (Buena)", LR:0.700, RF:0.750},
  {metrica:"F1 (Regular)", LR:0.120, RF:0.200},
  {metrica:"F1 (Mala)", LR:0.290, RF:0.420},
  {metrica:"AUC (Buena)", LR:0.720, RF:0.830},
  {metrica:"AUC (Regular)", LR:0.700, RF:0.790},
  {metrica:"AUC (Mala)", LR:0.740, RF:0.870}
];

const metricasLong = metricas.flatMap((d) => [
  {metrica: d.metrica, modelo: "Regresión Logística", valor: d.LR},
  {metrica: d.metrica, modelo: "Bosque Aleatorio", valor: d.RF}
]);

const cmRF = [
  {real:"Buena", pred:"Buena", v:0.70}, {real:"Buena", pred:"Regular", v:0.18}, {real:"Buena", pred:"Mala", v:0.12},
  {real:"Regular", pred:"Buena", v:0.40}, {real:"Regular", pred:"Regular", v:0.33}, {real:"Regular", pred:"Mala", v:0.27},
  {real:"Mala", pred:"Buena", v:0.25}, {real:"Mala", pred:"Regular", v:0.20}, {real:"Mala", pred:"Mala", v:0.55}
];

const rocPoints = [
  {clase:"Buena", fpr:0.00, tpr:0.00}, {clase:"Buena", fpr:0.10, tpr:0.62}, {clase:"Buena", fpr:0.35, tpr:0.88}, {clase:"Buena", fpr:1.00, tpr:1.00},
  {clase:"Regular", fpr:0.00, tpr:0.00}, {clase:"Regular", fpr:0.15, tpr:0.55}, {clase:"Regular", fpr:0.50, tpr:0.85}, {clase:"Regular", fpr:1.00, tpr:1.00},
  {clase:"Mala", fpr:0.00, tpr:0.00}, {clase:"Mala", fpr:0.10, tpr:0.68}, {clase:"Mala", fpr:0.35, tpr:0.91}, {clase:"Mala", fpr:1.00, tpr:1.00}
];

const importancia = [
  {feature:"PM₂.₅", valor:31.2},
  {feature:"CO", valor:26.4},
  {feature:"NO₂", valor:21.0},
  {feature:"PM₁₀", valor:12.8},
  {feature:"SO₂", valor:8.6}
];
```

# Modelos de clasificación

Se predijo el nivel de riesgo atmosférico a partir de PM₂.₅, PM₁₀, NO₂, CO y SO₂. O₃ se excluyó para evitar data leakage.

## Distribución de clases

| Nivel | Porcentaje | Observaciones |
| --- | ---: | ---: |
| Buena | 86.1% | 37,682 |
| Regular | 8.5% | 3,713 |
| Mala | 5.4% | 2,365 |

```js
Plot.plot({
  title: "Distribución del nivel de riesgo",
  width: 560,
  height: 240,
  rough: {},
  x: {label: "Porcentaje (%)"},
  y: {label: null},
  color: {legend: true},
  marks: [
    Plot.barX(clases, {x: "pct", y: "nivel", fill: d => coloresClases(d.nivel), stroke: "white", strokeWidth: 1.5}),
    Plot.text(clases, {x: "pct", y: "nivel", text: d => d.pct + "%", dx: 8, textAnchor: "start", fontSize: 11, fontWeight: "bold"})
  ]
})
```

## Comparación de métricas

```js
Plot.plot({
  title: "Regresión Logística vs Bosque Aleatorio",
  width: 720,
  height: 420,
  rough: {},
  marginLeft: 130,
  x: {label: "Valor"},
  y: {label: null},
  color: {legend: true, domain: ["Regresión Logística", "Bosque Aleatorio"], range: ["#4e79a7", "#f28e2b"]},
  marks: [
    Plot.barX(metricasLong, {x: "valor", y: "metrica", fill: d => coloresModelos(d.modelo), fy: "modelo", stroke: "white", strokeWidth: 1}),
    Plot.text(metricasLong, {x: "valor", y: "metrica", fy: "modelo", text: d => d.valor.toFixed(2), dx: 8, textAnchor: "start", fontSize: 9})
  ]
})
```

## Matriz de confusión del mejor modelo

```js
Plot.plot({
  title: "Matriz de confusión normalizada del Bosque Aleatorio",
  width: 360,
  height: 340,
  rough: {},
  marginLeft: 80,
  marginBottom: 60,
  color: {scheme: "Blues", domain: [0, 0.75], legend: true},
  marks: [
    Plot.cell(cmRF, {x: "pred", y: "real", fill: "v"}),
    Plot.text(cmRF, {x: "pred", y: "real", text: d => (d.v * 100).toFixed(0) + "%"})
  ]
})
```

## Curvas ROC

```js
Plot.plot({
  title: "Curvas ROC del Bosque Aleatorio",
  width: 520,
  height: 360,
  rough: {},
  x: {label: "False Positive Rate", domain: [0, 1]},
  y: {label: "True Positive Rate", domain: [0, 1]},
  color: {legend: true},
  marks: [
    Plot.line(rocPoints, {x: "fpr", y: "tpr", stroke: "clase", marker: true}),
    Plot.line([{x:0, y:0}, {x:1, y:1}], {x: "x", y: "y", strokeDasharray: "4 4"})
  ]
})
```

## Importancia de variables

```js
Plot.plot({
  title: "Importancia de variables en Bosque Aleatorio",
  width: 620,
  height: 280,
  rough: {},
  x: {label: "Importancia (%)"},
  y: {label: null},
  marks: [
    Plot.barX(importancia, {x: "valor", y: "feature", fill: "#f28e2b", stroke: "white", strokeWidth: 1.5}),
    Plot.text(importancia, {x: "valor", y: "feature", text: d => d.valor.toFixed(1), dx: 8, textAnchor: "start", fontSize: 10, fontWeight: "bold"})
  ]
})
```
