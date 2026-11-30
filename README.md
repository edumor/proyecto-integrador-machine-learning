# Predicción de tráfico en el portal de datos abiertos de Argentina

Proyecto de Machine Learning orientado a un problema de regresión: predecir la cantidad de consultas (`hits`) que recibe un dataset publicado en el portal de datos abiertos de Argentina, a partir de variables como el organismo que lo publica, el tipo de origen de la consulta (persona, buscador, rastreador de IA) y el mes.

## Dataset

["Consultas de datasets. Año 2025"](https://datos.gob.ar/dataset/consultas-de-datasets/resource/4a950a49-db1f-5b20-aa01-c12c190392c9), publicado por la Jefatura de Gabinete de Ministros en datos.gob.ar.

El notebook descarga el dataset completo directamente desde la fuente oficial al ejecutarse, así que no hace falta nada adicional para correrlo de punta a punta. En este repo dejé solo una muestra de 500 filas (`muestra_dataset_limpio.csv`) a modo de referencia rápida de cómo queda el dataset después de la limpieza.

## Qué hice

- Limpieza de datos (duplicados, valores faltantes) y análisis exploratorio.
- Transformación de variables (escalado, one-hot encoding) con `ColumnTransformer`.
- División en entrenamiento y prueba (80/20).
- Entrenamiento y comparación de dos modelos de regresión, Regresión Lineal y Random Forest, entrenados sobre `log1p(hits)` para manejar la distribución sesgada de la variable objetivo.
- Evaluación con MAE, RMSE y R², y validación cruzada de 5 folds.
- Visualización de resultados (predicción vs. real, residuos, importancia de variables) e interpretación.

## Resultado

Random Forest superó de forma consistente a la Regresión Lineal (R² en escala log: 0,217 vs. 0,187 en test; 0,215 vs. 0,186 en validación cruzada), aunque la diferencia no es enorme. Lo que más impactó en el resultado fue entrenar sobre `log1p(hits)` en vez del valor crudo de `hits`, más que la elección entre los dos modelos: sin esa transformación, los dos daban R² prácticamente nulo por el peso de los outliers de tráfico.

Ambos modelos subestiman sistemáticamente los picos de tráfico más extremos, que probablemente respondan a eventos puntuales que las variables disponibles no alcanzan a explicar.

## Stack

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Requests.

## Cómo correrlo

Abrir `proyecto_integrador_machine_learning.ipynb` en Google Colab o Jupyter. No requiere archivos externos: descarga y limpia el dataset en tiempo de ejecución, directo desde la fuente oficial.
