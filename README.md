# Analizador de Fuga de Clientes (Churn Prediction) 🚀

Este proyecto implementa una solución de **Machine Learning** de extremo a extremo para identificar clientes en riesgo de abandonar una empresa de telecomunicaciones. El flujo de trabajo abarca desde la extracción y limpieza de datos hasta la implementación de un modelo predictivo y el análisis de importancia de características.

## 🛠️ Stack Tecnológico
* **Lenguaje:** Python 3.12
* **Base de Datos:** SQL Server (Integración mediante SQLAlchemy y PyODBC)
* **Librerías principales:** Pandas, Scikit-Learn, Matplotlib, Seaborn
* **Entorno:** Visual Studio Code (Jupyter Notebooks)

## 📊 Metodología y Desarrollo
1.  **Ingeniería de Datos:** Limpieza de datos, traducción de categorías y manejo de valores nulos.
2.  **Integración SQL:** Almacenamiento y gestión de la "Capa Silver" de los datos en una base de datos relacional para asegurar la persistencia.
3.  **Pre-procesamiento:** Transformación de variables categóricas mediante **One-Hot Encoding** para compatibilidad con algoritmos matemáticos.
4.  **Modelado:** Implementación de una **Regresión Logística** entrenada con una división de datos 80/20 (Entrenamiento/Prueba).

## 📈 Resultados del Modelo
* **Precisión (Accuracy):** 78.75%
* **Hallazgo Principal:** El servicio de **Fibra Óptica** se identificó como el predictor de fuga más crítico, superando incluso al factor del costo mensual.
* **Segmentación de Riesgo:** El modelo permite clasificar a los clientes en categorías de riesgo para ejecutar campañas de retención focalizadas.

## 📁 Estructura del Proyecto
* `notebook.ipynb`: Proceso completo de análisis y modelado.
* `modelo_fuga_clientes.pkl`: Modelo entrenado y listo para producción.
* `scripts/`: Consultas SQL y scripts de conexión.

---
*Desarrollado como proyecto de ingeniería de datos y machine learning.*