---
title: Conclusiones y trabajo futuro
---

```js
import * as Plot from "npm:@observablehq/plot";

const resultados = [
  {nombre: "Zona", valor: 174.86},
  {nombre: "Temporada", valor: 5.76},
  {nombre: "Interacción", valor: 0.78},
  {nombre: "Predicción", valor: 0.87}
];

const prioridades = [
  {linea: "Integrar meteorología", impacto: 95},
  {linea: "Extender a varios años", impacto: 92},
  {linea: "Alertas operativas", impacto: 81},
  {linea: "Mapa por hora", impacto: 74}
];
```

# Conclusiones

El análisis muestra que la calidad del aire en la ZMVM no es uniforme. Las diferencias entre zonas son claras, el efecto de la temporada existe y el nivel de riesgo puede anticiparse con modelos supervisados.

## Principales resultados

- El efecto de la zona sobre O3 es altamente significativo.
- La temporada seca incrementa el ozono promedio.
- La interacción zona × temporada no fue significativa.
- Random Forest obtuvo el mejor desempeño para identificar riesgo alto.
- El Suroeste aparece como perfil espacial atípico en clustering.

## Resumen de hallazgos

```js
Plot.plot({
  title: "Resumen de resultados",
  width: 680,
  height: 280,
  x: {label: "Intensidad del resultado"},
  y: {label: null},
  marks: [
    Plot.barX(resultados, {x: "valor", y: "nombre"}),
    Plot.text(resultados, {x: "valor", y: "nombre", text: d => String(d.valor), dx: 8, textAnchor: "start"})
  ]
})
```

## Interpretación

La evidencia apunta a una dinámica fotoquímica diferenciada. El Suroeste concentra mayores niveles de O3 aun sin presentar el mismo patrón de partículas y NO2 que otras zonas, lo que sugiere un mecanismo atmosférico distinto y no solo mayor emisión local directa.

## Limitaciones

- Solo se analizó 2022.
- No se incorporaron variables meteorológicas explícitas.
- El clustering se hizo con pocos perfiles agregados.

## Trabajo futuro

```js
Plot.plot({
  title: "Prioridades de trabajo futuro",
  width: 680,
  height: 280,
  x: {label: "Impacto esperado"},
  y: {label: null},
  marks: [
    Plot.barX(prioridades, {x: "impacto", y: "linea"}),
    Plot.text(prioridades, {x: "impacto", y: "linea", text: d => String(d.impacto), dx: 8, textAnchor: "start"})
  ]
})
```

1. Integrar meteorología.
2. Incorporar varios años de observación.
3. Desarrollar un sistema de alertas operativas.
4. Añadir visualización temporal por hora.
