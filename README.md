# TaxisNY - Análisis de viajes mediante embeddings

Proyecto académico del módulo de Aprendizaje Automático de la especialización en Big Data e Inteligencia Artificial.

## Objetivo

Analizar las zonas de recogida y destino de los vehículos de transporte de Nueva York mediante embeddings aprendidos por una red neuronal, utilizando la duración de los viajes como variable objetivo.

Posteriormente, se aplica PCA para representar los embeddings en dos dimensiones e identificar categorías con comportamientos diferenciados.

## Dataset

- Fuente: [Sample of NYC Taxi Trip Data 2019 - Kaggle](https://www.kaggle.com/datasets/ismaeldwikat/fair-sample-of-fhv-trip-records-2019)
- Registros originales: 200.000
- Registros tras la limpieza: 199.960
- Columnas originales: 7
- Formato: CSV

También se utiliza la tabla oficial de correspondencias de zonas de la [NYC Taxi & Limousine Commission](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page).

Los archivos CSV no están incluidos en el repositorio.

## Tecnologías

- Python 3.12
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow 2.21.0
- Keras
- uv
- Git y GitHub

## Metodología

1. Carga y exploración del dataset.
2. Tratamiento de valores nulos y duplicados.
3. Cálculo de la duración de los viajes.
4. Análisis de frecuencias y agrupación de categorías poco frecuentes.
5. División en entrenamiento, validación y prueba.
6. Codificación mediante LabelEncoder.
7. Construcción y entrenamiento de una red neuronal.
8. Evaluación frente a un modelo de referencia.
9. Extracción de embeddings y aplicación de PCA.
10. Estudio de la categoría correspondiente al aeropuerto JFK.

## Arquitectura del modelo

- Dos entradas categóricas independientes.
- Dos capas de embeddings de 9 dimensiones.
- Concatenación de los embeddings.
- Capa densa de 64 neuronas con activación ReLU.
- Dropout del 30 %.
- Una neurona de salida para regresión.
- Optimizador Adam.
- Función de pérdida MAE.
- EarlyStopping.

## Resultados

| Métrica | Resultado |
|---|---:|
| Registros válidos | 199.960 |
| Categorías de recogida agrupadas | 233 |
| Categorías de destino agrupadas | 236 |
| Parámetros entrenables | 5.502 |
| Épocas de entrenamiento | 30 |
| MAE de validación | 8,1896 min |
| MAE de prueba | 8,2201 min |
| MAE del baseline | 9,3867 min |
| Reducción del error | 12,43 % |
| Varianza explicada PCA recogida | 96,74 % |
| Varianza explicada PCA destino | 96,18 % |

El análisis de los embeddings ha permitido identificar el aeropuerto JFK como una categoría con un comportamiento diferenciado, asociado a viajes de mayor duración.

## Estructura del proyecto

```text
TaxisNY/
├── data/
│   ├── .gitkeep
│   ├── sample.csv
│   └── taxi_zone_lookup.csv
├── .gitignore
├── README.md
├── requirements.txt
└── taxis_ny.ipynb
```

Los archivos CSV deben descargarse antes de ejecutar el notebook.

## Instalación

El proyecto utiliza Python 3.12 y uv para gestionar el entorno virtual.

```bash
git clone https://github.com/mma-wirtz/TaxisNY.git
cd TaxisNY

uv python install 3.12
uv venv --python 3.12 .venv
source .venv/bin/activate

uv pip install -r requirements.txt

python -m ipykernel install --user --name taxis-ny --display-name "Python (Taxis NY)"
```

## Descarga de los datos

Descargar el archivo sample.csv desde Kaggle y colocarlo en la carpeta data/.

Para descargar la tabla oficial de correspondencias de zonas:

```bash
curl -L --fail "https://d37ci6vzurychx.cloudfront.net/misc/taxi_zone_lookup.csv" -o data/taxi_zone_lookup.csv
```

## Ejecución

Abrir el proyecto desde VS Code:

```bash
code .
```

Seleccionar el kernel Python (Taxis NY) o el intérprete del entorno virtual y ejecutar todas las celdas del notebook taxis_ny.ipynb.

No es necesario disponer de una GPU para ejecutar el proyecto.

Los resultados del entrenamiento pueden presentar pequeñas variaciones dependiendo del entorno de ejecución.

## Estado del proyecto

- [x] Preparación del entorno
- [x] Descarga y carga del dataset
- [x] Análisis de valores nulos
- [x] Limpieza y preparación de los datos
- [x] Análisis de categorías y frecuencias
- [x] División en entrenamiento, validación y prueba
- [x] Agrupación de categorías poco frecuentes
- [x] Codificación mediante embeddings
- [x] Entrenamiento y evaluación del modelo
- [x] Reducción de dimensionalidad mediante PCA
- [x] Estudio de una categoría destacada
- [x] Conclusiones y documentación