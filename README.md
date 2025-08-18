# DS-challenge-Telecom-X-2
# 📊 Predicción de Cancelación de Clientes en Telecom X  

## 🎯 Objetivo del Proyecto  
El propósito de este proyecto es **predecir la cancelación (churn) de clientes** en Telecom X, una empresa ficticia del sector de las telecomunicaciones.  

A través de este análisis se busca:  
- Identificar **patrones de comportamiento** en los clientes que cancelan el servicio.  
- Evaluar las **variables más influyentes** en la predicción de cancelación.  
- Entrenar y comparar **modelos de machine learning** para determinar el más adecuado.  

---

## 🛠️ Herramientas y Librerías Utilizadas  

**Lenguaje:** Python 3  
**Entornos recomendados:** Google Colab o Jupyter Notebook  

**Librerías principales:**  
- `pandas`  
- `numpy`  
- `matplotlib`  
- `seaborn`  
- `scikit-learn`  
- `imbalanced-learn`  

**Asistencia en el desarrollo:**  
ChatGPT (OpenAI), utilizado como apoyo en la **estructuración, explicación y optimización** del proyecto.  

---

## 📂 Estructura del Proyecto  

1. **Exploración y Preparación de Datos**  
   - Extracción y limpieza del dataset.  
   - Eliminación de columnas irrelevantes.  
   - Codificación de variables categóricas (encoding).  
   - Análisis de valores nulos y duplicados.  

2. **Análisis Exploratorio**  
   - Verificación de la proporción de cancelación (Churn).  
   - Visualización de patrones y correlaciones.  
   - Identificación de variables relevantes.  

3. **Preprocesamiento**  
   - Balanceo de clases (SMOTE).  
   - Normalización / estandarización de variables.  

4. **Modelado Predictivo**  
   - Separación en **train/test**.  
   - Entrenamiento de modelos:  
     - **Regresión Logística**  
     - **Random Forest**  
     - (con y sin SMOTE)  
   - Evaluación de métricas (precisión, recall, f1-score, matriz de confusión).  

5. **Interpretación y Conclusiones**  
   - Análisis de importancia de variables.  
   - Identificación de los factores que más influyen en el churn.  

---

## 📈 Resultados Principales  

- Los modelos mostraron un **buen equilibrio entre precisión y recall**, siendo **Random Forest con SMOTE** el que obtuvo mejor desempeño en la detección de clientes que cancelan.  
- Las variables más influyentes fueron:  
  - **Tipo de contrato**  
  - **Servicios adicionales** (fibra óptica, streaming, telefonía)  
  - **Gasto total (Charges.Total)**  
- El uso de **SMOTE** mejoró el recall en comparación con modelos entrenados en datos desbalanceados.  

---

## 🚀 Próximos Pasos  

- Evaluar métricas adicionales: **ROC-AUC** y **PR-AUC**.  
- Probar modelos adicionales (ej. **KNN, XGBoost**).  
- Implementar **optimización de hiperparámetros** con `GridSearchCV` o `RandomizedSearchCV`.  
- Considerar técnicas de **feature selection** para reducir dimensionalidad.  

---

## ▶️ Cómo Ejecutar el Proyecto  

1. Clona este repositorio en tu equipo local o en Google Colab:  
   ```bash
   git clone https://github.com/tu_usuario/TelecomX_Churn.git
