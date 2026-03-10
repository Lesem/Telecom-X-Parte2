# 📡 Telecom X: Predicción de Abandono de Clientes (Churn) - Parte 2

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-0078D4?style=for-the-badge&logo=microsoft-azure&logoColor=white)

## 📋 Descripción del Proyecto
Este repositorio contiene la segunda fase del proyecto de análisis de **Telecom X**, enfocada en el desarrollo de modelos de **Machine Learning** capaces de predecir la cancelación de servicios (*churn*). 

Tras un análisis exploratorio inicial, el objetivo aquí es construir un pipeline robusto de preprocesamiento y modelado para identificar proactivamente a los clientes en riesgo, permitiendo a la empresa pasar de una postura reactiva a una estrategia de retención optimizada.

## 🎯 Misión y Objetivos
La misión principal es prever qué clientes tienen mayor probabilidad de cancelar sus servicios utilizando técnicas de aprendizaje supervisado.

* **Preprocesamiento:** Tratamiento de datos, codificación de variables categóricas y normalización.
* **Análisis Estadístico:** Estudio de correlaciones para la selección de variables predictoras.
* **Modelado:** Entrenamiento y evaluación de múltiples clasificadores.
* **Interpretación:** Análisis de importancia de variables y generación de *insights* estratégicos.

## 🛠️ Tecnologías Utilizadas
* **Lenguaje:** Python 3.x
* **Entorno:** Google Colab / Jupyter Notebooks
* **Librerías Clave:**
    * `pandas` & `numpy`: Manipulación de estructuras de datos.
    * `matplotlib` & `seaborn`: Visualización de correlaciones y métricas.
    * `scikit-learn`: Implementación de modelos y métricas de evaluación.

## 📈 Hallazgos Principales (Insights)
Basado en el análisis de importancia de variables, los factores que más influyen en la cancelación en Telecom X son:
1.  **Antigüedad (*Tenure*):** Los clientes nuevos presentan un riesgo significativamente mayor.
2.  **Cargos Mensuales:** Existe una sensibilidad directa al precio en los segmentos de mayor facturación.
3.  **Tipo de Facturación:** Los usuarios con facturación electrónica muestran patrones de fricción que correlacionan con el abandono.

## 🚀 Estrategias de Retención Propuestas
* **Programa de Bienvenida:** Incentivos específicos para clientes en sus primeros 6 meses.
* **Ajuste de Valor:** Auditorías de cuenta proactivas para usuarios con cargos elevados.
* **Optimización Digital:** Mejora de la experiencia de usuario en plataformas de pago y soporte.

## 📂 Estructura del Repositorio
* `Telecom_X_Parte_2.ipynb`: Notebook principal con todo el flujo de trabajo.
* `data/`: (Opcional) Carpeta con el dataset tratado utilizado.
* `README.md`: Descripción del proyecto.

---
**Desarrollado por:** Lesem Uriel Silva  
*Analista de Machine Learning en formación*
