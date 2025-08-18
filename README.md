# DS-challenge-Telecom-X-2
# 📊 Predicción de Tasa de Cancelación / Evasión de Clientes en Telecom X  

## 🎯 Objetivo del Proyecto  
El propósito de este proyecto es **predecir la cancelación (churn) de clientes** o **prediciendo la evasión de clientes** en Telecom X, una empresa ficticia del sector de las telecomunicaciones.  
A través de este análisis se busca:  
- Identificar **patrones de comportamiento** en los clientes que cancelan el servicio.  
- Evaluar las **variables más influyentes** en la predicción de cancelación.  
- Entrenar y comparar **modelos de machine learning** para determinar el más adecuado.  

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

## 📈 Resultados Principales  

- El Random Forest balanceado con SMOTE demostró mayor capacidad para identificar tanto los factores de riesgo (contrato mensual, fibra óptica, cargos altos) como los de retención (antigüedad, servicios adicionales).
- La Regresión Logística aporta valor explicativo, confirmando relaciones direccionales claras entre las variables y el churn, aunque con menor amplitud.
- En conjunto, Random Forest resulta más adecuado para la predicción operativa, mientras que la Regresión Logística es útil para análisis estratégico.

## 🛠️ Herramientas y Librerías Utilizadas  

**Lenguaje:**  
- ✅ Python  

**Entornos recomendados:**  
- ✅ Google Colab  
- ✅ Jupyter Notebook  

**Librerías y tecnologías principales:**  
- ✅ Pandas  
- ✅ Numpy  
- ✅ Matplotlib  
- ✅ Seaborn  
- ✅ sklearn.preprocessing  
- ✅ sklearn.compose  
- ✅ sklearn.model_selection  
- ✅ sklearn.ensemble  
- ✅ sklearn.metrics  

## ▶️ Cómo Ejecutar el Proyecto  

- Clona este repositorio en tu equipo local o en Google Colab:
  https://github.com/Gabrielaqf16/DS-challenge-Telecom-X-2
- Abre el archivo "Telecom_X_Parte_2.ipynb" en Google Colab o Jupyter Notebook.
- Sube el archivo "datos_normalizados_telecomX.csv"
- Ejecuta las celdas de manera secuencial para reproducir el flujo del análisis y visualizar los resultados completos en cada etapa.

## ✍️ Autor
Gabriela Quispe Farfán -- [gabrielaqf16](https://github.com/gabrielaqf16)
