# Aprendizaje No Supervisado · Clustering

Proyecto del Bootcamp de Data Analyst de Factoría F5, basado en el taller [DA-Project-Unsupervised-ML](https://github.com/Factoria-F5-madrid/DA-Project-Unsupervised-ML).

## Objetivo

Aplicar técnicas de **aprendizaje no supervisado** (reducción de dimensionalidad, clustering y detección de anomalías) a dos datasets de naturaleza distinta, para comparar cómo cambian el preprocesado, los algoritmos y la forma de validar según el tipo de datos.

## Notebooks

### 🍄 Setas (datos categóricos, con etiqueta)
**Dataset:** [Mushroom Classification](https://www.kaggle.com/datasets/uciml/mushroom-classification)

- Limpieza de nulos encubiertos y columnas constantes
- One-Hot Encoding
- Reducción de dimensionalidad con PCA y t-SNE
- Random Forest como línea base supervisada
- Clustering: K-Means, Aglomerativo, GMM y DBSCAN
- Validación con la etiqueta real (ARI y NMI)
- Detección de anomalías con Isolation Forest

### 💳 Tarjetas de crédito (datos numéricos, sin etiqueta)
**Dataset:** [Credit Card Dataset for Clustering](https://www.kaggle.com/datasets/arjunbhasin2013/ccdata)

- EDA, imputación de nulos con la mediana y análisis del sesgo
- Escalado con StandardScaler
- Reducción de dimensionalidad con PCA y t-SNE
- Clustering: K-Means, Aglomerativo, GMM y DBSCAN
- Validación con métricas internas (silhouette, Davies-Bouldin, Calinski-Harabasz)
- Interpretación de los segmentos de clientes para una estrategia de marketing
- Detección de anomalías con Isolation Forest

## Librerías

Pandas · NumPy · Matplotlib · Seaborn · Plotly · Scikit-learn · SciPy

## Cómo ejecutarlo

```bash
python -m venv .venv
.venv\Scripts\activate        # Windows
source .venv/bin/activate     # Mac/Linux
pip install -r requirements.txt
```

Abre los notebooks en VS Code o Jupyter, selecciona el kernel `.venv` y ejecuta todas las celdas.

## Autores

- Javier Carnero Frías · [@jcarfri](https://github.com/jcarfri)
- Dani · [@usuario-de-dani](https://github.com/usuario-de-dani)