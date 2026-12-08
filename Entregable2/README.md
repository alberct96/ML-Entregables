# Práctica 2 ML: Predicción de la demanda eléctrica en España

Práctica 2 de la asignatura de Machine Learning (Máster en Inteligencia Artificial, UMU, curso 2026/27). Todos los ficheros de esta práctica están en la carpeta `Entregable2/` del repositorio.

El objetivo es predecir la **demanda eléctrica real diaria del sistema peninsular para los 7 días siguientes** (*t+1, …, t+7*) a partir de la información disponible hasta el día *t*, con datos abiertos de Red Eléctrica de España (REData) entre el 1 de enero de 2021 y el 31 de diciembre de 2023. El modelo debe poder usarse en la práctica, así que al predecir solo puede utilizar la información que realmente existe en ese instante. Los modelos se construyen con `skforecast`.

**Estado:** notebook completo.

**Resultado:** el modelo final es un Ridge recursivo con los 7 últimos días de demanda y variables de calendario. En el test (2023) obtiene un MAE de 900 MW y un MAPE del 3,23 %, un 35 % menos de MAE que repetir la semana anterior.

## Componentes del grupo

- Alberto Caballero Tello (alberto.caballerot@um.es)
- Cesar Martín Castellanos (cesar.m@um.es)
- Jose Francisco González (josefrancisco.gonzalem@um.es)

## Estructura de la carpeta

| Fichero | Descripción |
|---|---|
| `ML-Entregable2.ipynb` | Notebook principal: EDA, preprocesado, selección de variables, modelos, evaluación, análisis estadísticos y conclusiones |
| `data/ree_horario.csv` | Demanda real, prevista y programada (MW) y precios spot y PVPC (€/MWh), una fila por hora (26.280 filas) |
| `data/ree_generacion_diaria.csv` | Energía generada por tecnología (MWh), una fila por día (1.095 filas) |
| `requirements.txt` | Librerías y versiones exactas usadas |
| `Practica_2_Machine_Learning_Demanda_Ele_ctrica.pdf` | Enunciado de la práctica |

## Cómo reproducirlo

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/alberct96/ML-Entregables.git
   cd ML-Entregables/Entregable2
   ```
2. Crear y activar un entorno virtual (Python 3.12):
   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # Linux / Mac
   source .venv/bin/activate
   ```
3. Instalar las dependencias:
   ```bash
   pip install -r requirements.txt
   ```
4. Abrir `ML-Entregable2.ipynb` con Jupyter o VS Code y ejecutar todas las celdas en orden. El notebook usa rutas relativas a su carpeta (`data/`), así que el directorio de trabajo debe ser `Entregable2/` (es lo que hacen por defecto Jupyter y VS Code).

La ejecución completa tarda unos minutos, porque incluye la búsqueda de hiperparámetros.

Además de las librerías de la asignatura, se usa `holidays` para obtener los festivos de cada comunidad autónoma. Está incluida en `requirements.txt` y no necesita conexión a internet.

La semilla aleatoria está fijada (`SEED = 42`) para que los resultados sean reproducibles.

## Evolución del proyecto

### Semana 1 (23 nov - 29 nov): puesta en marcha y análisis exploratorio

- Creada la carpeta `Entregable2/` con el enunciado y los datos.
- `requirements.txt` con las versiones fijadas de la asignatura, incluidas `skforecast`, `statsmodels` y `optuna`.
- Notebook con la estructura de la práctica según el enunciado: análisis exploratorio, preprocesado, selección de variables, modelado con `skforecast`, evaluación, análisis estadísticos (opcional) y conclusiones.
- EDA completo en el apartado 1 del notebook. Principales hallazgos:
  - **Días incompletos**: la demanda real tiene 6 días a los que les faltan horas. Su media diaria no es representativa, así que se tratan como nulos.
  - **Tendencia y estacionalidad**: la demanda baja ligeramente cada año, desciende los sábados y domingos y tiene dos máximos y dos mínimos anuales.
  - **Festivos**: un festivo entre semana tiene una demanda parecida a la de un domingo. Se considera festivo el que lo es en al menos la mitad de las comunidades peninsulares (30 días en los tres años). Para obtenerlos se añade la librería `holidays`.
  - **Previsiones de REE**: son casi iguales a la demanda real del mismo día, pero los datos no indican con cuánta antelación se publican.
- Resumen de 15 problemáticas, con su tratamiento propuesto, en el apartado 1.12.
- Inicio del preprocesado (apartado 2): partición temporal, con 2021-2022 para entrenamiento y validación y 2023 para test, y reconstrucción de los días incompletos.

### Semana 2 (30 nov - 6 dic): preprocesado, modelos y evaluación

- **Preprocesado (apartado 2)**: eliminación de variables vacías, redundantes o con pocos datos y tratamiento de las variables auxiliares.
- **Esquema de evaluación**: validación temporal con ventana expansiva. Se predicen 52 semanas de 2022 y el modelo se reentrena cada semana. Los días reconstruidos no se usan como objetivo al entrenar ni cuentan en las métricas.
- **Modelos (apartado 4)**: naïve estacional como referencia, Ridge recursivo, Ridge directo y LightGBM recursivo (con y sin diferenciación). Los retardos y los hiperparámetros se ajustan con búsqueda bayesiana (`optuna`).
- **Evaluación en test (apartado 5)**: MAE, RMSE, MAPE y MASE, con el error desglosado por festivos, horizonte y trimestre.
- **Análisis estadísticos (apartado 6)**: test de Diebold-Mariano con ajuste de Holm, bootstrap por semanas y diagnóstico de los errores. Los tres modelos ajustados mejoran al naïve de forma significativa, pero entre ellos no hay diferencias significativas.

### Semana 3 (7 dic - 13 dic): selección de variables, revisión y conclusiones

- **Refactorización del preprocesado**: se reutilizan las tablas del EDA, y el escalado se hace dentro de cada modelo para que en cada fold solo use sus datos de entrenamiento.
- **Selección de variables (apartado 3)**: se analiza qué variables se conocen al predecir y se comparan en validación. Las de calendario reducen el MAE un 37 % en el Ridge y un 24 % en el LightGBM. Las previsiones de REE, el precio y la generación, con su valor de 7 días antes, se descartan porque no aportan una mejora clara.
- **Revisión de los apartados 4 a 6**: se elimina código repetido, las métricas pasan a un subapartado propio y las observaciones se ajustan a los resultados que se muestran.
- **Modelo final**: la elección del Ridge recursivo se justifica con los resultados de validación y por su sencillez (apartado 4.8), y el test queda solo para estimar su error.
- **Intervalos de predicción y uso del modelo (apartados 5.2 y 5.3)**: intervalo del 80 % calibrado con los errores de validación (conformal), que en 2023 cubre el 76,8 % de los días, frente al 64,4 % si se usan los errores de entrenamiento. Con el modelo entrenado con 2021-2023 se predice la primera semana de 2024.
- **Conclusiones**: valoración cuantitativa y cualitativa (complejidad, interpretabilidad y robustez), aprendizaje, limitaciones y posibles mejoras.
