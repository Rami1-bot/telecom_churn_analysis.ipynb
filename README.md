# 📊 Telecom X - Churn Prediction

Proyecto de **Data Science y Machine Learning** enfocado en analizar y predecir la **cancelación de clientes (Churn)** en una empresa de telecomunicaciones.

El objetivo principal es identificar los factores que influyen en la pérdida de clientes y desarrollar **modelos predictivos** que permitan anticipar el churn y apoyar la toma de decisiones estratégicas para mejorar la retención de clientes.

---

## 🎯 Objetivo del Proyecto

El proyecto busca responder las siguientes preguntas clave:

* ¿Qué características tienen los clientes que cancelan el servicio?
* ¿Cuáles son los factores que influyen en la pérdida de clientes?
* ¿Es posible predecir qué clientes tienen mayor probabilidad de cancelar?

A partir del análisis de datos y modelos de **Machine Learning**, se propone una estrategia basada en datos para **reducir el churn y mejorar la fidelización de clientes**.

---

## 📂 Dataset

El dataset contiene información de clientes de **Telecom X**, incluyendo diferentes variables relacionadas con su perfil y comportamiento.

Las principales variables incluyen:

* Datos demográficos
* Servicios contratados
* Tipo de contrato
* Método de pago
* Cargos mensuales
* Antigüedad del cliente
* Estado de cancelación (**Churn**)

Este conjunto de datos permite analizar patrones de comportamiento asociados con la cancelación del servicio.

---

## 🧠 Tecnologías Utilizadas

Este proyecto fue desarrollado utilizando herramientas comunes en **Data Science y Machine Learning**:

* 🐍 **Python**
* 📊 **Pandas**
* 🔢 **NumPy**
* 📉 **Matplotlib**
* 🎨 **Seaborn**
* 🤖 **Scikit-learn**
* ☁ **Google Colab**

---

## 🔎 Proceso de Análisis

El proyecto sigue un flujo de trabajo típico de **Data Science**.

### 1️⃣ Exploración de datos (EDA)

En esta etapa se analizó el comportamiento de las variables para comprender mejor el dataset:

* Distribución de variables
* Identificación de valores nulos
* Análisis de churn por categorías
* Visualización de patrones en los datos

---

### 2️⃣ Limpieza de datos

Se realizaron procesos de preparación para mejorar la calidad del dataset:

* Eliminación o tratamiento de valores nulos
* Conversión de variables categóricas
* Normalización de variables numéricas

Estas transformaciones permiten preparar los datos para el entrenamiento de modelos.

---

### 3️⃣ Modelado predictivo

Se entrenaron diferentes modelos de **Machine Learning** para predecir la probabilidad de cancelación de los clientes.

Los modelos utilizados fueron:

* **Logistic Regression**
* **Random Forest**

Estos modelos permiten identificar patrones en los datos que están asociados con el churn.

---

### 4️⃣ Evaluación de modelos

El desempeño de los modelos fue evaluado utilizando métricas comunes de clasificación:

* **Accuracy**
* **Recall**
* **F1 Score**
* **ROC-AUC**

Estas métricas permiten medir qué tan bien el modelo predice la cancelación de clientes.

---

## 📈 Resultados

Los modelos lograron un rendimiento aproximado de:

* **Accuracy ≈ 80%**

Los resultados muestran un buen desempeño en la identificación de clientes con riesgo de cancelación.

La **Regresión Logística** presentó un rendimiento ligeramente superior en este dataset, ofreciendo un modelo interpretable para entender los factores asociados al churn.

---

## 🔑 Principales Factores de Churn

El análisis permitió identificar las variables con mayor influencia en la cancelación de clientes:

* **Antigüedad del cliente (Tenure)**
* **Tipo de contrato**
* **Cargos mensuales**
* **Servicios adicionales**
* **Método de pago**

Estos factores pueden ser utilizados para desarrollar estrategias de retención más efectivas.

---

## 💡 Recomendaciones

Con base en los resultados obtenidos, se sugieren las siguientes estrategias para reducir el churn:

* Implementar **programas de fidelización temprana**
* Incentivar **contratos de largo plazo**
* Ofrecer **bundles de servicios**
* Revisar **estructuras de precios**
* Aplicar **segmentación de clientes basada en riesgo de churn**

Estas acciones pueden contribuir a mejorar la **retención de clientes y la estabilidad de ingresos**.

---

## 📁 Estructura del Proyecto

```
telecom-churn-analysis
│
├── telecom_churn_analysis.ipynb
├── telecomx_datos_limpios.csv
├── analisis_churn_resumen.txt
└── README.md
```

---

## 🚀 Cómo Ejecutar el Proyecto

### 1️⃣ Clonar el repositorio

```bash
git clone https://github.com/tu-usuario/telecom-churn-analysis.git
```

### 2️⃣ Instalar dependencias

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### 3️⃣ Ejecutar el notebook

Abrir el archivo:

```
telecom_churn_analysis.ipynb
```

en **Jupyter Notebook** o **Google Colab**.

---

## 👨‍💻 Autor

Proyecto desarrollado por:

**Carolhay**

Estudiante de **Ingeniería de Sistemas**

Intereses:

* Data Science
* Machine Learning
* Ciberseguridad
