# 📊 Análisis Multivariado de Hábitos de Vida y su Relación con la Obesidad

**Universidad Nacional de Colombia — Facultad de Ciencias**  
**Programa de Estadística | Estadística Descriptiva Multivariada**  
**Periodo:** 2025-2

---

## 👥 Integrantes
- Marcos Noriega  
- Divey Ortiz  

**Docente:** Oscar Melo

---

## 📌 Descripción del Proyecto

Este proyecto aplica técnicas de **estadística multivariada** para analizar la relación entre los hábitos de vida (alimentación, actividad física, consumo de agua, uso de tecnología, etc.) y los niveles de obesidad en una muestra de individuos.

Se utiliza el dataset **ObesityDataSet_raw_and_data_sinthetic.csv**, que contiene variables tanto cuantitativas como cualitativas sobre hábitos y características físicas de los participantes.

---

## 🔍 Técnicas Aplicadas

| Técnica | Descripción |
|---|---|
| **Análisis Descriptivo** | Resúmenes, tablas de frecuencia e histogramas |
| **Análisis de Componentes Principales (ACP)** | Reducción de dimensionalidad en variables cuantitativas |
| **Análisis de Correspondencias Múltiples (ACM)** | Exploración de variables categóricas |
| **Clustering K-means** | Agrupación de individuos según variables físicas |
| **Correlación Canónica** | Relación entre hábitos y morfología corporal |

---

## 📁 Estructura del Repositorio

```
📦 proyecto-obesidad/
├── PROYECTO_FINAL.Rmd        # Documento R Markdown con todo el análisis
├── PROYECTO_FINAL.pdf        # Reporte final compilado (opcional)
├── ObesityDataSet_raw_and_data_sinthetic.csv  # Dataset utilizado
└── README.md                 # Este archivo
```

---

## 🧰 Requisitos

### R y librerías necesarias

Asegúrate de tener **R (≥ 4.0)** y **RStudio** instalados. Las siguientes librerías son necesarias:

```r
install.packages(c(
  "readr", "dplyr", "tidyr", "ggplot2",
  "GGally", "corrplot", "factoextra", "FactoMineR",
  "psych", "ade4", "knitr", "RColorBrewer",
  "viridis", "readxl", "CCA", "CCP", "Matrix", "FactoClass"
))
```

---

## ▶️ Cómo ejecutar el proyecto

1. Clona el repositorio:
   ```bash
   git clone https://github.com/TU_USUARIO/TU_REPOSITORIO.git
   cd TU_REPOSITORIO
   ```

2. Abre `PROYECTO_FINAL.Rmd` en **RStudio**.

3. Asegúrate de que el archivo `ObesityDataSet_raw_and_data_sinthetic.csv` esté en la misma carpeta.

4. Haz clic en **"Knit"** para compilar el documento en PDF o HTML.

---

## 📊 Dataset

- **Fuente:** [UCI Machine Learning Repository — Obesity Levels Dataset](https://archive.ics.uci.edu/dataset/544/estimation+of+obesity+levels+based+on+eating+habits+and+physical+condition)
- **Registros:** 2111 individuos
- **Variables:** 17 originales + IMC calculado

### Variables principales

| Variable | Descripción |
|---|---|
| `EDAD`, `ALTURA`, `PESO`, `IMC` | Características físicas |
| `AF` | Frecuencia de actividad física |
| `CV` | Consumo de vegetales |
| `CH2O` | Consumo de agua diario |
| `UT` | Tiempo de uso de tecnología |
| `NIV_OB` | Nivel de obesidad (variable objetivo) |

---

## 📝 Principales Hallazgos

- El **ACP** sobre variables físicas evidencia que el **IMC y el peso** explican la mayor parte de la varianza.
- El **ACM** revela asociaciones entre el nivel de obesidad y hábitos como el consumo de alcohol y el medio de transporte.
- El **clustering K-means** (k=4) agrupa a los individuos de forma coherente con los niveles de obesidad reportados.
- La **correlación canónica** muestra que la **actividad física** es el hábito más fuertemente asociado con una morfología de menor IMC y mayor estatura (correlación canónica = 0.454, p < 0.001).

---

## 📄 Licencia

Proyecto académico — Universidad Nacional de Colombia, 2025.