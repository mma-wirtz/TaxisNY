# TaxisNY - Análisis de viajes mediante embeddings

Proyecto académico del módulo de Aprendizaje Automático de la especialización en Big Data e Inteligencia Artificial.

## Objetivo

Analizar las zonas de recogida y destino de los vehículos de transporte de Nueva York mediante embeddings aprendidos por una red neuronal, utilizando la duración de los viajes como variable objetivo.

## Dataset

- Fuente: [Sample of NYC Taxi Trip Data 2019 - Kaggle](https://www.kaggle.com/datasets/ismaeldwikat/fair-sample-of-fhv-trip-records-2019)
- Registros originales: 200.000
- Columnas originales: 7
- Formato: CSV

Por motivos de tamaño, el dataset no está incluido en el repositorio. Para ejecutar el proyecto es necesario descargar el archivo `sample.csv` y colocarlo en la carpeta `data/`.

## Tecnologías

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow
- Keras
- uv

## Instalación

El proyecto utiliza Python 3.12 y TensorFlow 2.21.0.

Para gestionar la versión de Python y el entorno virtual, utilizo `uv`.

```bash
uv python install 3.12
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -r requirements.txt
python -m ipykernel install --user --name taxis-ny --display-name "Python (Taxis NY)"
```

Una vez instalado el entorno, es necesario seleccionar su kernel en VS Code y ejecutar el notebook `taxis_ny.ipynb`.

El archivo `sample.csv` debe estar ubicado en la carpeta `data/`.


## Estado del proyecto

- [x] Preparación del entorno
- [x] Descarga y carga del dataset
- [x] Análisis de valores nulos
- [x] Limpieza y preparación de los datos
- [x] Análisis de categorías y frecuencias
- [x] División en entrenamiento, validación y prueba
- [x] Agrupación de categorías poco frecuentes
- [x] Codificación mediante embeddings
- [ ] Reducción de dimensionalidad mediante PCA
- [ ] Estudio de categorías y conclusiones
