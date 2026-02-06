# 📊 Telecom X – Análisis de Evasión de Clientes

## 🎯 Objetivo del Proyecto

Identificar **patrones y factores** que influyen en la cancelación del servicio por parte de los clientes, con el fin de:

- Comprender el comportamiento de los clientes 📉
- Detectar perfiles con mayor riesgo de churn ⚠️
- Apoyar la toma de decisiones estratégicas 💡

---

## 🗂️ Descripción del Dataset

El conjunto de datos se proporciona en formato **JSON** y contiene información sobre:

- 👤 Datos demográficos de los clientes
- 📡 Servicios contratados (internet, soporte, seguridad, streaming)
- 💳 Información de facturación y pagos
- 🚪 Variable objetivo: **Churn** (Yes / No)

Algunos registros presentan valores vacíos en la variable _Churn_, los cuales fueron tratados durante el análisis.

---

## 🛠️ Tecnologías Utilizadas

- 🐍 **Python**
- 📦 **Pandas**
- 🔢 **NumPy**
- 📊 **Matplotlib**
- 📓 **Jupyter Notebook**

---

## 🔄 Proceso de Análisis

1. **📥 Extracción**

   - Descarga de datos desde un archivo JSON (API de GitHub)
   - Conversión a DataFrame usando `pandas.json_normalize`

2. **🧹 Limpieza y Preparación**

   - Normalización de textos
   - Conversión de columnas numéricas
   - Creación de variables auxiliares:
     - `Cuentas_Diarias`
     - `Churn_bin`
   - Manejo de valores faltantes

3. **🔍 Análisis Exploratorio**

   - Distribución general del churn
   - Churn por:
     - Tipo de contrato
     - Servicio de internet
     - Método de pago
     - Servicios adicionales
     - Antigüedad del cliente (tenure)

4. **🧠 Conclusiones y Recomendaciones**
   - Identificación de factores clave asociados a la evasión
   - Propuestas de acciones para reducir el churn

---

## 📌 Principales Hallazgos

✔️ Los contratos **mensuales** presentan mayor tasa de churn  
✔️ Los clientes con **menor antigüedad** tienden a abandonar más rápido  
✔️ Cargos mensuales elevados están asociados a mayor evasión  
✔️ Los servicios adicionales (soporte y seguridad) ayudan a reducir el churn  
✔️ Los métodos de pago automáticos presentan menor tasa de cancelación

---

## 📄 Archivos del Proyecto

- 📓 `TelecomX_Churn_Analisis_Elaborado.ipynb` → Notebook principal
- 📄 `Informe_Final_TelecomX_Churn.pdf` → Informe final
- 📝 `Informe_Final_TelecomX_Churn.docx` → Versión editable (Google Docs / Word)
- 📘 `README.md` → Descripción del proyecto (este archivo)

---

## 🚀 Próximos Pasos (Opcional)

- 🤖 Construir un **modelo predictivo de churn**
- 📈 Evaluar métricas como accuracy, precision y recall
- 🎯 Implementar estrategias de retención basadas en los resultados

---

Proyecto desarrollado como parte del **Challenge Telecom X: análisis de evasión de clientes**, del promama **Oracle Next Education (ONE)**, impartido por **Alura LATAM**, con fines académicos y de aprendizaje.
