# Aprendizaje No Supervisado · Clustering

Proyecto del Bootcamp de Data Analyst de Factoría F5, basado en el taller [DA-Project-Unsupervised-ML](https://github.com/Factoria-F5-madrid/DA-Project-Unsupervised-ML).

## Objetivo

Aplicar técnicas de **aprendizaje no supervisado** (reducción de dimensionalidad, clustering y detección de anomalías) a dos datasets de naturaleza distinta, para comparar cómo cambian el preprocesado, los algoritmos y la forma de validar según el tipo de datos.

## Notebooks

### 🍄 Setas (datos categóricos, con etiqueta)

- Limpieza de nulos encubiertos y columnas constantes
- One-Hot Encoding
- Reducción de dimensionalidad con PCA y t-SNE
- Random Forest como línea base supervisada
- Clustering: K-Means, Aglomerativo, GMM y DBSCAN
- Validación de los clusters con la etiqueta real
- Detección de anomalías con Isolation Forest

### 💳 Tarjetas de crédito (datos numéricos, sin etiqueta)

- EDA, imputación de nulos con la mediana y análisis del sesgo
- Escalado de las variables
- Reducción de dimensionalidad con PCA y t-SNE
- Clustering: K-Means, Aglomerativo, GMM y DBSCAN
- Comparación de algoritmos con métricas internas
- Interpretación de los segmentos de clientes para una estrategia de marketing
- Detección de anomalías con Isolation Forest

## Datos

| Dataset | Fuente |
|---|---|
| Setas | [Mushroom Classification (Kaggle)](https://www.kaggle.com/datasets/uciml/mushroom-classification) |
| Tarjetas de crédito | [Credit Card Dataset for Clustering (Kaggle)](https://www.kaggle.com/datasets/arjunbhasin2013/ccdata) |

Los CSV están incluidos en el repositorio, así que los notebooks se pueden ejecutar directamente tras clonarlo.

## Estructura

```
├── credit_card/
│   ├── data/
│   └── Clustering-creditcard_notebook.ipynb
├── mushrooms/
│   ├── data/
│   ├── Clustering-Mushrooms_notebook.ipynb
│   └── Clustering-PCA_notebook.ipynb
├── .gitignore
├── requirements.txt
└── README.md
```

## Conclusión

No existe un algoritmo ni una métrica que funcione mejor en todos los casos: el preprocesado, la medida de distancia y la forma de validar dependen del tipo de datos y de si se dispone o no de una etiqueta.

## Autores

- Javier Carnero Frías · [@jcarfri](https://github.com/jcarfri)
- Dani · [@usuario-de-dani](https://github.com/usuario-de-dani)