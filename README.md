# TelecomX - Predicción de Churn de Clientes

## 📊 Descripción del proyecto

Este proyecto analiza y predice el **abandono de clientes (churn)** en la empresa TelecomX utilizando técnicas de **Machine Learning**.

El objetivo es identificar qué clientes tienen mayor probabilidad de cancelar el servicio para ayudar a la empresa a desarrollar **estrategias de retención más efectivas**.

---

## 🎯 Objetivo

Desarrollar un modelo predictivo capaz de identificar clientes con alto riesgo de abandono utilizando datos históricos de clientes y sus servicios contratados.

---

## 🛠 Tecnologías utilizadas

* Python
* pandas
* scikit-learn
* matplotlib
* seaborn

---

## 📂 Etapas del proyecto

1. **Carga de datos**
2. **Limpieza y preprocesamiento**
3. **Transformación de variables**
4. **División de datos (train/test)**
5. **Entrenamiento del modelo**
6. **Evaluación del modelo**
7. **Interpretación de resultados**

---

## 🤖 Modelo utilizado

Se utilizó un modelo de **Regresión logística** para predecir la probabilidad de churn de los clientes.

---

## 📈 Resultados

El modelo obtuvo los siguientes resultados en el conjunto de prueba:

* **Accuracy:** 77%
* **Precision (Churn):** 0.67
* **Recall (Churn):** 0.23
* **F1-score:** 0.34

Esto indica que el modelo logra clasificar correctamente la mayoría de los clientes, aunque presenta dificultades para detectar todos los casos de abandono debido al **desbalance de clases** en el dataset.

---

## 🔎 Principales hallazgos

El análisis del modelo permitió identificar factores asociados a una mayor probabilidad de churn:

* Clientes con **servicio de Internet de fibra óptica**
* Determinadas características del **perfil del cliente**
* Variables relacionadas con los **servicios contratados**

Estos insights pueden ayudar a la empresa a identificar clientes con mayor riesgo de abandono y desarrollar estrategias de retención más efectivas.

---

## 📌 Posibles mejoras

Para mejorar el desempeño del modelo se podrían aplicar:

* Técnicas de **balanceo de clases**
* Modelos adicionales como **Random Forest**
* Optimización de hiperparámetros
* Feature engineering adicional

---

## 📁 Estructura del repositorio

```
telecomx-churn-prediction
│
├── TelecomX_Churn_Analysis.ipynb
├── datos_tratados.csv
└── README.md
```

---

## 🚀 Autor

Proyecto desarrollado por Luz Diazccomo parte de un desafío de análisis de datos y machine learning.
