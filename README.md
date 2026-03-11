# Predicción de Costos Médicos y Clasificación de Riesgos (Machine Learning)

Este proyecto aplica técnicas de **Machine Learning** para modelar y comprender los factores que influyen en los **costos médicos de asegurados en Estados Unidos**, utilizando el dataset **Medical Cost Personal Dataset**.

El análisis incluye **modelos de regresión para predicción de costos** y **modelos de clasificación para identificar perfiles de riesgo**.

---

## 1.Objetivo del Proyecto

El estudio se divide en dos tareas principales:

### 1.1. Regresión (Predicción de Costos Médicos)

Construir modelos predictivos capaces de estimar el **costo médico individual (`charges`)** a partir de variables demográficas y de estilo de vida.

Variables utilizadas:

- Edad
- Sexo
- Índice de masa corporal (**BMI**)
- Número de hijos
- Hábito de fumar
- Región de residencia

---

### 1.2. Clasificación (Detección de Fumadores)

Entrenar un modelo de **Regresión Logística** para predecir si un individuo es **fumador (`smoker`)** en casos donde esta información esté ausente.

Este enfoque puede ayudar a **aseguradoras** a:

- Detectar inconsistencias en declaraciones de clientes  
- Identificar perfiles de mayor riesgo  
- Reducir posibles pérdidas financieras  

---

## 2.Dataset

El conjunto de datos utilizado proviene del libro:

**Machine Learning with R — Brett Lantz**

Contiene **1,338 registros** con las siguientes variables:

| Variable | Descripción |
|--------|-------------|
| age | Edad del asegurado |
| sex | Sexo |
| bmi | Índice de masa corporal |
| children | Número de hijos dependientes |
| smoker | Hábito de fumar |
| region | Región de residencia |
| charges | Costos médicos facturados |

Dataset disponible en:

·         Página Kaggle: https://www.kaggle.com/datasets/mirichoi0218/insurance

·         Descarga Kaggle API: https://www.kaggle.com/api/v1/datasets/download/mirichoi0218/insurance

---

## 3. Instrucciones para Reproducir el Proyecto

#### Requisitos

Asegúrate de tener instalado **Python 3** y las siguientes librerías:
- numpy
- pandas
- matplotlib
- seaborn
- scikit-learn

Puedes instalarlas con:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn

```

## 4. Resultados Principales

### Modelos de Regresión (Predicción de Costos)

Se evaluaron tres modelos para estimar los **costos médicos individuales (`charges`)**.

| Modelo | R² (Varianza explicada) | MAE (Error promedio) |
|------|------|------|
| Baseline (Regresión Lineal) | 0.8127 | $3,202.43 |
| Polinomial + Ridge | **0.8138** | **$3,145.82** |
| Polinomial + RidgeCV | 0.8119 | $3,167.40 |

**Mejor modelo:**  
El modelo **Polinomial + Ridge** obtuvo el mejor desempeño, logrando:

- Mayor capacidad explicativa (R² = **81.38%**)
- Menor error promedio (**MAE = $3,145.82**)

---

### Modelo de Clasificación (Detección de Fumadores)

Se entrenó un modelo de **Regresión Logística** para predecir la variable `smoker`.

| Métrica | Valor |
|------|------|
| ROC-AUC | **0.985** |
| Accuracy | **0.955** |
| Precisión | 0.85 |
| Recall | 0.98 |
| F1-score | 0.91 |

**Interpretación general del modelo:**

- El **ROC-AUC de 0.985** indica una capacidad casi perfecta para distinguir entre fumadores y no fumadores.
- El modelo logra identificar la mayoría de los fumadores correctamente gracias a su **alto recall (0.98)**.

---

### Umbral de Clasificación Recomendado

Se determinó un **umbral óptimo de 0.44** para la probabilidad de clasificación.

Este umbral permite:

- Detectar más casos de **alto riesgo**
- Reducir posibles **subdeclaraciones de fumadores**
- Mejorar la evaluación de riesgo para aseguradoras
