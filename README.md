# 🌍 Análisis y Predicción de la Calidad del Aire en la ZMVM

Un sitio interactivo y educativo construido con **Observable Framework** que presenta un análisis completo de la calidad del aire en la Zona Metropolitana del Valle de México.

## 🎯 Características

✨ **Diseño Profesional y Moderno**
- Estética oscura y moderna con paleta de colores consistente
- Tipografía clara y legible
- Componentes visuales atractivos

📚 **Contenido Estructurado**
- 7 secciones temáticas coherentes
- Explicaciones detalladas de cada análisis
- Tablas interactivas y visualizaciones

🔬 **Análisis Científico Completo**
- ANOVA de dos factores
- Modelos de Machine Learning (Regresión Logística, Random Forest)
- Análisis de agrupamiento (PCA, K-Means, Isolation Forest)
- Estadística descriptiva y exploratoria

💾 **Datos Reales**
- 43,800 registros horarios del año 2022
- 5 zonas geográficas de la ZMVM
- 6 contaminantes criterio

## 🚀 Inicio Rápido

### Instalación

```bash
# Navega al directorio del proyecto
cd calidad-aire-zmvm

# Instala dependencias (si aún no lo has hecho)
npm install

# Inicia el servidor de desarrollo
npm run dev
```

El sitio estará disponible en `http://localhost:3000`

### Construcción para Producción

```bash
npm run build
```

Esto genera la carpeta `dist/` lista para despliegue.

## 📖 Estructura del Sitio

### 1. **Inicio** (`/`)
- Presentación general del proyecto
- Hallazgos clave resumidos
- Estadísticas principales (43,800 registros, 6 contaminantes, etc.)
- Enlaces de navegación a todas las secciones

### 2. **Metodología** (`/metodologia`)
- Fuentes de datos (SEDEMA, Red RAMA)
- Procedimiento paso a paso (7 pasos del análisis)
- Tabla de tecnologías utilizadas
- Consideraciones metodológicas y limitaciones

### 3. **Análisis Exploratorio** (`/exploratorio`)
- Estadística descriptiva de contaminantes
- Tabla de distribuciones (media, mediana, percentiles)
- Análisis de correlaciones
- Variabilidad por zona y temporada
- Distribución del nivel de riesgo

### 4. **ANOVA & Estadística** (`/anova`)
- Modelo ANOVA de dos factores
- Hipótesis evaluadas y resultados (p-valores, F-estadísticos)
- Prueba post-hoc Tukey HSD
- Verificación de supuestos (normalidad, homocedasticidad, independencia)

### 5. **Modelos de Clasificación** (`/modelos`)
- Comparación Regresión Logística vs Random Forest
- Matriz de confusión y métricas
- Importancia de variables
- Curvas ROC One-vs-Rest
- Limitaciones operativas

### 6. **Agrupamiento Espacial** (`/clustering`)
- PCA: Componentes principales y varianza explicada
- K-Means: Composición de clusters
- Isolation Forest: Validación independiente
- Perfiles de contaminación por cluster

### 7. **Conclusiones** (`/conclusiones`)
- Resumen de hipótesis evaluadas
- 6 hallazgos principales
- Limitaciones del estudio
- Recomendaciones para trabajo futuro (3 prioridades)
- Tabla de referencia rápida

## 🎨 Personalización

### Colores
Los colores están definidos en `src/style.css` usando variables CSS:
```css
--primary-color: #667eea;      /* Azul violeta */
--secondary-color: #764ba2;    /* Púrpura */
--success-color: #90EE90;      /* Verde claro */
--warning-color: #FFB6C6;      /* Rosa */
--danger-color: #FF6B6B;       /* Rojo */
```

### Tipografía
Sistema de tipografía por defecto es system fonts:
```css
font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, ...
```

Edita `src/style.css` para cambiar fuentes, colores o espaciados.

## 📊 Datos

Los datos base están incrustados en los archivos Markdown como:
- Tablas con estadísticas
- Resultados de análisis
- Métricas de modelos

Para actualizar con nuevos datos:
1. Regenera los análisis en el notebook Python
2. Actualiza los valores en los archivos `.md` correspondientes
3. Reconstruye el sitio: `npm run build`

## 🔧 Tecnologías

- **Observable Framework**: Framework para sitios de datos interactivos
- **D3.js**: Visualización (opcional, para gráficos avanzados)
- **Arquero**: Análisis tabular (opcional)
- **Markdown**: Contenido estructurado

## 📱 Responsividad

El sitio es completamente responsive:
- Funciona en desktop, tablet y móvil
- Grid layouts automáticos
- Tipografía escalable
- Tablas adaptables

## 🌐 Despliegue

### GitHub Pages
```bash
# Construye el sitio
npm run build

# Sube a GitHub Pages
git add dist/
git commit -m "Deploy sitio calidad aire"
git push origin main
```

### Vercel
```bash
# Conecta el repositorio a Vercel
npm run build

# Vercel desplegará automáticamente en cada push
```

### Netlify
Similar a Vercel, configura el build command como `npm run build`

## 📝 Licencia

Este proyecto es de uso educativo y de investigación.

## 👥 Autores

**Iris Jasso** (227242-6)  
**Daniela Méndez** (258331-9)  
**Andrés Trejo** (234275-4)

**Profesor:** Pedro Ulises Salazar Sánchez  
**Institución:** Universidad Iberoamericana, Ciudad de México  
**Fecha:** 8 de Mayo, 2026

## 📬 Contacto

Para preguntas sobre el análisis:
- Consulta el notebook original en Google Colab
- Revisa la documentación completa en el PDF del reporte

---

**Última actualización:** Mayo 2026  
**Versión:** 1.0.0
