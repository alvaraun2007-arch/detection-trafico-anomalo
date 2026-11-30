# # Prototipo de Detección Inteligente de Tráfico Anómalo (PCA + Isolation Forest)

Repositorio con el código fuente y modelos entrenados para la detección no supervisada de tráfico anómalo en redes utilizando el dataset CICIDS2017.

## Archivos incluidos
* `Modelo_deteccion.ipynb.ipynb`: Cuaderno de Jupyter con la limpieza de datos, estandarización, reducción dimensional (PCA) y evaluación del modelo.
* `scaler.pkl`: Parámetros entrenados de `StandardScaler`.
* `pca_22.pkl`: Transformación PCA ajustada a 22 componentes principales (95 % de varianza).
* `isolation_forest_opt.pkl`: Modelo *Isolation Forest* optimizado (100 árboles, 1024 muestras).

## Requisitos e instalación
1. Descargar los archivos CSV de `CICIDS2017` desde Kaggle (`Benign-Monday-WorkingHours.pcap_ISCX.csv` y `Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv`).
2. Instalar las dependencias ejecutando:
   `pip install pandas numpy scikit-learn matplotlib seaborn joblib`
3. Ejecutar las celdas del cuaderno `.ipynb` en Visual Studio Code o Jupyter Notebook.
