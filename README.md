# Flex | Clasificación de tickets y predicción de downtime

Proyecto académico del Tecnológico de Monterrey sobre tickets de mantenimiento de Flex. El estudio usa la descripción de cierre y el nombre del equipo para clasificar el dispositivo asociado a un ticket. Con un conjunto de datos distinto, estima horas de paro, identifica paros de más de 2.5 horas y ordena equipos según el riesgo de registrar un ticket correctivo en los próximos 1 o 7 días.

## Notebooks del proyecto

| Etapa | Notebook | Propósito |
| --- | --- | --- |
| Exploración | [`eda_flex.ipynb`](eda_flex.ipynb) | Calidad de datos, distribución del downtime, concentración de horas por equipo y asociaciones entre variables. |
| Limpieza exploratoria | [`Limpieza_flex.ipynb`](Limpieza_flex.ipynb) | Inspección y tratamiento de registros correctivos, columnas redundantes, duplicados y faltantes. |
| Mapeo inicial | [`mapeo_description_problem.ipynb`](mapeo_description_problem.ipynb) | Experimentos con TF–IDF, regresión logística, embeddings multilingües y BETO. Agrupa las categorías poco frecuentes en `otros`. |
| Mapeo final | [`mapeo_description_problemV2.ipynb`](mapeo_description_problemV2.ipynb) | Clasificador jerárquico de 37 dispositivos con BETO y LinearSVC. |
| Modelado de downtime | [`prediccion_downtime_version2.ipynb`](prediccion_downtime_version2.ipynb) | Regresión de duración, clasificación de paros prolongados y anticipación de tickets correctivos. |

El EDA, el mapeo V2 y el modelado de downtime leen sus archivos de Excel directamente y preparan sus propios datos. Puedes ejecutar cualquiera de ellos por separado. Los notebooks de limpieza y mapeo inicial documentan etapas exploratorias.

## Cómo ejecutar el proyecto

### 1. Descargar el repositorio

La rama publicada `ari/downtime` contiene los notebooks de todas las etapas. En una copia que ya tengas, ubícate en la raíz del repositorio y cambia a esa rama si estás en otra.

```bash
git clone --branch ari/downtime https://github.com/Peripera/Reto-segundo-parcial-FLEX.git
cd Reto-segundo-parcial-FLEX
```

### 2. Colocar los datos

Consigue los archivos originales a través del equipo del proyecto y copia cada libro en la carpeta local `Datos/`. Conserva las mayúsculas, los espacios y las extensiones. Git ignora esta carpeta.

| Ruta desde la raíz | Hoja | Contenido |
| --- | --- | --- |
| `Datos/Clasificacion de Tickets 2021.xlsm` | `Data` | 11,150 registros originales y 41 variables. El mapeo usa `Equipment Name`, `Work Description (Close Details)` y `Dispositivo` como etiqueta. |
| `Datos/Resumen Downtime Current.xlsx` | `2024` | 10,167 filas originales y 28 variables. Se usa en el EDA, la limpieza y el modelado de downtime. Las aperturas del conjunto estudiado abarcan del 2 de enero de 2025 al 23 de agosto de 2026. |

Para el modelado de downtime, conserva los encabezados `Ticket`, `Opened`, `Update`, `Corrective`, `Downtime`, `Equipo`, `Equipo 26`, `Brand`, `Model`, `Description 9`, `ISSUE 13`, `Sub system 27` y `Device 28`. La duración se lee en horas.

### 3. Instalar el entorno

Usa Python 3.12, que corresponde al kernel registrado en los notebooks finales. Instala primero las dependencias para el EDA, la limpieza y el modelado de downtime.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab ipykernel nbconvert pandas numpy scipy scikit-learn matplotlib seaborn openpyxl
```

En Windows con PowerShell, usa `py -3.12 -m venv .venv` y activa el entorno con `.\.venv\Scripts\Activate.ps1`. Después ejecuta el mismo comando de instalación.

Si ya tienes un entorno `.venv`, comprueba con `python --version` tras activarlo. Si usa otra versión de Python, crea un entorno nuevo con Python 3.12 y actívalo para los pasos siguientes.

Para el mapeo final, instala las dependencias adicionales en el mismo entorno.

```bash
python -m pip install "torch>=2.6" "transformers>=4.57,<5" datasets accelerate nltk
python -m nltk.downloader stopwords
```

Si también quieres ejecutar el mapeo inicial, instala su dependencia de embeddings con `python -m pip install sentence-transformers "transformers>=4.57,<5"`.

El mapeo descarga los modelos públicos al primer uso. Para el ajuste fino de BETO se recomienda una GPU compatible con PyTorch. El EDA y el modelado de downtime pueden ejecutarse en CPU. [BETO cased](https://huggingface.co/dccuchile/bert-base-spanish-wwm-cased) · [BETO uncased](https://huggingface.co/dccuchile/bert-base-spanish-wwm-uncased)

### 4. Abrir y ejecutar los notebooks

Desde la raíz del repositorio, con el entorno activo, registra el kernel y abre JupyterLab.

```bash
python -m ipykernel install --user --name flex --display-name "Python 3.12 (Flex)"
python -m jupyterlab
```

1. Selecciona el kernel **Python 3.12 (Flex)** en el notebook que quieras correr.
2. Ejecuta las celdas de arriba abajo con **Run → Run All Cells**. Para repetir una corrida desde cero, reinicia el kernel antes de ejecutarlas.
3. Para reproducir el estudio, revisa primero `eda_flex.ipynb` y ejecuta después `mapeo_description_problemV2.ipynb` y `prediccion_downtime_version2.ipynb`. Mantén la celda del mapeo V2 que excluye `otros` para usar las 37 clases del paper.

También puedes ejecutar el modelado de downtime desde la terminal. El notebook ejecutado se guarda en `ejecuciones/` y los CSV se escriben en `resultados_downtime_final/`.

```bash
python -m nbconvert --to notebook --execute --ExecutePreprocessor.kernel_name=flex --ExecutePreprocessor.timeout=1800 --output-dir=ejecuciones prediccion_downtime_version2.ipynb
```

## Metodología

### Clasificación de dispositivos

El mapeo V2 combina el nombre del equipo con la descripción de cierre y elimina palabras vacías en español. Al filtrar valores faltantes quedan 5,219 registros. Se excluyen las categorías con menos de 25 ejemplos, lo que deja 3,743 registros y 37 clases. El conjunto de evaluación contiene 1,123 registros de una partición aleatoria 70/30 estratificada por macro-categoría.

El primer nivel combina BETO y LinearSVC con pesos 0.75 y 0.25, respectivamente. Una puntuación máxima de al menos 0.90 dirige el registro al especialista de Mecánica y actuadores, Electrónica, control y sensores, u Operación y proceso. Mecánica y Operación usan LinearSVC. Electrónica y el modelo global de respaldo combinan BETO y LinearSVC con pesos 0.80 y 0.20. El respaldo asigna un dispositivo cuando el registro queda por debajo del umbral.

### Duración y paros prolongados

El notebook filtra los registros correctivos con apertura y duración válidas. De las 10,167 filas originales conserva 7,716 y las consolida en 4,694 tickets. La etiqueta de duración suma las horas de paro de las filas de cada ticket. Un paro se considera prolongado si supera 2.5 horas.

- **Escenario A.** Usa equipo, tipo, marca, modelo, calendario e historial disponible al abrir el ticket. Para utilizar una duración histórica, el notebook exige que su marca `Update` sea anterior a la apertura que se está evaluando.
- **Escenario B.** Añade las categorías de diagnóstico `ISSUE 13`, `Sub system 27` y `Device 28`. Aplica cuando se dispone de esa información.

Las dos tareas usan una partición aleatoria por ticket de 60 % para entrenamiento, 20 % para validación y 20 % para prueba, estratificada por paro prolongado. El código reconstruye el historial con las fuentes permitidas para cada partición. La regresión compara la mediana por equipo con Ridge y Gradient Boosting sobre `log(1 + downtime_h)`, y selecciona por MAE en horas tras la transformación inversa. La clasificación compara regresión logística y Gradient Boosting con PR–AUC, calculada como precisión promedio, y elige el umbral por F1 en validación.

### Anticipación de tickets correctivos

Al cierre de cada día, el modelo estima si se abrirá al menos un ticket correctivo para el equipo en los próximos 1 o 7 días. El panel contiene 39,261 observaciones equipo–día de 69 equipos con al menos 20 tickets en el periodo inicial de entrenamiento. Se comparan la frecuencia de tickets de los últimos 30 días, regresión logística y Gradient Boosting.

La validación comienza el 27 de diciembre de 2025 y la prueba el 26 de abril de 2026. Se excluyen las observaciones cuyo horizonte cruza el siguiente corte. La referencia de 30 días se interpreta como una puntuación para ordenar equipos.

## Resultados del estudio

| Tarea | Resultado en evaluación |
| --- | --- |
| Clasificación de 37 dispositivos | Exactitud de **0.64** y F1 macro de **0.56**. El primer nivel envió 631 de 1,123 registros a especialistas (56.2 %), con exactitud de 0.89 en la macro-categoría de ese subconjunto. |
| Duración | MAE de **1.395 h** para la mediana por equipo en A y **1.371 h** para Ridge en B. Entre los paros prolongados, Ridge obtuvo un MAE de 4.054 h frente a 4.627 h de la referencia. |
| Paros prolongados | Gradient Boosting obtuvo PR–AUC de **0.340** en A y **0.381** en B. La prevalencia de paros largos en prueba fue de 20.3 %. |
| Anticipación a 1 día | PR–AUC de **0.159** para regresión logística y **0.152** para la referencia de 30 días. |
| Anticipación a 7 días | PR–AUC de **0.532** para regresión logística y **0.512** para la referencia. La precisión en el 10 % mejor puntuado fue de 61.2 %. |

El EDA guarda las figuras en [`figuras_univariado/`](figuras_univariado/). El notebook de downtime regenera las tablas `validacion_*.csv`, `metricas_*.csv` y un ranking retrospectivo ilustrativo en [`resultados_downtime_final/`](resultados_downtime_final/). Los reportes de mapeo se muestran en las salidas de los notebooks. JupyterLab permite consultar esas salidas guardadas, las figuras y los CSV antes de ejecutar el código.

### Límites de interpretación

- El mapeo aplica a tickets con descripción de cierre y a los 37 dispositivos evaluados. Algunos ajustes del clasificador aprovecharon datos de prueba para seleccionar la época de entrenamiento, por lo que las métricas pueden ser optimistas.
- La evaluación aleatoria de duración y paros prolongados mide desempeño retrospectivo. La anticipación usa una prueba cronológica y estima la apertura de tickets, que depende del registro operativo.
- El umbral seleccionado produjo 647 falsas alarmas en A y 385 en B. El ranking de anticipación mostró mejoras pequeñas frente al recuento reciente de tickets.

## Problemas comunes

| Síntoma | Qué revisar |
| --- | --- |
| `FileNotFoundError` o mensaje para ubicar el Excel | Ejecuta desde la raíz y comprueba la ruta `Datos/` y el nombre exacto del archivo. |
| Error de hoja o columnas faltantes | Comprueba que el libro original conserva la hoja `Data` o `2024`, según el notebook, y sus encabezados. |
| `ModuleNotFoundError` o kernel `torch-clean` no disponible | Selecciona **Python 3.12 (Flex)** e instala las dependencias con el entorno activo. |
| Faltan las palabras vacías o el tokenizador | Comprueba la conexión y el acceso a los recursos descargados. Repite `python -m nltk.downloader stopwords` si falta el corpus. |
| El entrenamiento de BETO agota memoria | Reduce los valores de `per_device_train_batch_size` y `per_device_eval_batch_size` en la celda correspondiente. Este ajuste puede cambiar los resultados del entrenamiento. |

## Organización de ramas

| Rama publicada | Contenido |
| --- | --- |
| `main` | EDA y figuras univariadas. |
| `mapeoQaAB` | Desarrollo del mapeo inicial y V2. |
| `Downtime` | Etapa intermedia con limpieza y notebooks de mapeo. |
| `ari/downtime` | Versión integrada con EDA, limpieza, mapeo, predicción de downtime y resultados. |

