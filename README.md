# ATP-Match-Prediction 🇺🇸
Machine Learning model that estimates the probability of a player winning a match based on ATP tournament history, using only past matches as input information.
It also includes examples showcasing the generation of a tournament from scratch as well as arbitrary head-to-head matchups between players.

## Main Idea
Predict who will win a professional tennis match and explain the reasoning behind the decision using each player's match history, evaluating whether the model outperforms the official ATP ranking.

## Lifecycle

### Planning & Data Acquisition

**Objective:** Build a classification model that estimates a player's win probability against an opponent, along with a tournament simulator powered by those probabilities.

**Scope:** Go through the entire Data Science project lifecycle.

**Framework:** The SCRUM framework was used to carry out the project in an academic setting, with the following roles:
* **Product Owners:** Professors, responsible for setting the vision and development priorities.
* **Scrum Master:** Guiding the methodology while the entire team collaborates side-by-side across each phase of the data lifecycle.

### ETL
Initially, a search for a reliable data source was conducted, resulting in the selection of the following repository:
* **Repository:** *https://github.com/Tennismylife/TML-Rankings-Database*

### Extraction Phase
Extraction is performed in batches (*batch extraction*) because the data is bounded. When running the notebook to fetch data from the repository, a finite dataset is retrieved and processed in a single pass to generate a unified file—meaning there is no continuous streaming flow.

The extraction strategy is a **full snapshot** (full load): every time the script is re-executed, all yearly files are re-downloaded from the repository. This guarantees that any modifications or corrections made in the source repository are reflected in our updated data. This decision was made based on the data volume and the nature of the data source.

**Execution patterns used:**
* *Pull*: The script fetches the data directly from the repository.
* *On-demand*: Triggered manually whenever the notebook is executed.

### Transformation Phase
During this phase, statistical criteria and domain knowledge decisions were applied to deliver a cleaner and more readable output for downstream lifecycle stages.
The initial datasets transformed were `Players` and `Tournaments`:
* Missing value (null) and outlier analysis using box plots.
  ![Boxplot-Graphs](./images/boxplot_graphs.png)
* Missing value analysis by tournament level.
---
After completing the null, outlier, and domain analysis, the Transformation Pipeline was integrated, yielding the following results:

![Transformation-Pipeline-Results](./images/transformation_pipeline_end.png)

### Load Phase
Following the transformation phase, clean datasets free of null values and outliers were obtained, enabling greater effectiveness in the subsequent stages.

### Modeling & Results Analysis
Symmetric modeling and Feature Engineering were implemented to predict the winner of a matchup. The key design decisions were:
* **Chronological match ordering:** Matches were sorted by date, tournament, round, and match number, assigning a unique chronological identifier called *match_id*.
* **Data Leakage Prevention:** All features are calculated using strictly the prior match history of each player.
* **Feature Engineering:** Derived by retrieving the complete historical record of each player up to that point.

  ![Variables](./images/characteristic_of_variables.png)
---
**Temporal split:** Our model uses ATP match data from the year 2000 onward (up to the latest matches available in the repository).
Given this, the train/test split was defined as follows:
* **Train set:** Matches played before January 1, 2024.
* **Test set:** Matches played from January 1, 2024 onward.

### *Modeling Phase*
Three ML models were trained and compared against a baseline (the official ATP Ranking), as each algorithm learns patterns differently.
To select the final model, performance was evaluated on the test set:

![metrics](./images/metrics_of_model_test.png)

![matrix_roc_curve](./images/matrix_and_roc_curve.png)

### Implementation
After evaluating model performance, the following implementations were built:

#### Individual Matchup Prediction
Predicts the outcome of a head-to-head match between two professional tennis players.
The prediction takes into account the tournament type, court surface, and match format (number of sets).
![first_prediction](./images/match_prediction.png)

#### Quarterfinals Tournament Prediction
For this simulation, an 8-player bracket was built featuring the top-ranked ATP players available in our dataset.
![second_prediction](./images/stars_tournament_predict.png)

#### 32-Player Tournament Prediction
This tournament was randomly generated without bias to observe how the model responds to typical scenarios, simulating the full progression of the tournament from start to finish.
![Round-of-32](./images/32_players_tournament_1.png)
![Round-of-16-to-Semifinals](./images/32_players_tournament_2.png)
![Finals](./images/32_players_tournament_3.png)
![full_tournament](./images/tournament.png)

## Technologies
* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Jupyter Notebook

---

# ATP-Match-Prediction 🇪🇸
Modelo de ML que permite estimar la probabilidad que tiene un jugador de ganar un partido basandose en los partidos de los torneos ATP, solo utiliza los partidos anteriores como información.
A su vez también cuenta con unos ejemplos donde se permite ver la generación de un torneo desde 0 hasta enfrentamientos arbitrarios entre jugadores.

## Idea principal
Predecir quién ganará un partido de tenis profesional y explicar el porque de la decisión haciendo uso del historial de cada jugador, comprobando si este mismo supera la clasificación oficial.

## Ciclo de vida

### Planificación y obtención de datos

**Objetivo:** Construir un modelo de clasificación que estime la probabilidad de victoria de un jugador frente a otro, y un simulador de torneos que use esas probabilidades.

**Alcance:** Transitar por todo el ciclo de vida del proceso de Ciencia de Datos.

**Marco de Trabajo:** Se realizó uso de SCRUM Framework para llevar a cabo el proyecto dentro del ámbito académico. En donde los roles fueron:
* **Product Owners:** Docentes, siendo los encargados de fijar la visión y prioridades del desarrollo.
* **Scrum Master:** Quien guiará la metodología y todo el equipo trabajará a la par en cada fase de los datos.

### ETL
Inicialmente se realizo una búsqueda de la fuente de datos, de la cual obtuvimos los datos de el siguiente repositorio: 
* **Repositorio:** *https://github.com/Tennismylife/TML-Rankings-Database*

### Fase de extracción
La extracción es realizada por lotes (batch), esto se debe a que los datos que tenemos son acotados (bouned) por lo que al ejecutar el notebook y obtener los datos del repositorio tomamos un conjunto finitos de datos y son procesados de una sola pasada hasta generar un archivo unificado, por ende no existe un flujo continuo (streaming).
La extracción realizada es una full snapshot o carga completa, al momento de re-ejecutar el script se vuelven a bajar los años del repositorio, de esta forma evitamos que ante cualquier modificación del repositorio, se obtengan los datos actualizados del mismo. Esta decisión fue tomada debido a el volúmen de datos y la fuente de origen de los daots.
**Patrónes de ejecución utilizado:** 
* *Pull*: El script se encarga de buscar los datos al repositorio.
* *On demand*: Se ejecuta tras realizar el pull, y es manual al ejecutar el notebook.

### Fase de Transformación
Durante esta fase se utilizarón criterios estadísticos y decisiones de dominio de negocio, para otorgar un resultado mucho más limpio y legible para las posteriores etapas del ciclo de vida.
Los datasets iniciales en donde se realizo la fase de transformación fueron en Players y Torneos.
* Se realizarón análisis de valores nulos y outliers mediante gráficos de caja (Box-plot)
 ![Gráficos-Boxplot](./images/boxplot_graphs.png)
* Análisis de Nulos por nivel de torneo.
---
Tras realizar el análisis de valores nulos, outliers y del dominio del negocio se realiza la integración de la Pipeline de Transformación se obtuvieron los siguientes resultados:

![Transformation-Pipeline-Results](./images/transformation_pipeline_end.png)

### Fase de Carga
Tras la fase de transformación, se logro la obtención de los datasets limpios, sin valores nulos y outliers, lo cual permite lograr mayor efectividad en las siguientes etapas.

### Modelado y Análisis de Resultados
Se realizo un modelado simétrico e Ingeniería de Características, lo cual es ideal para permitir predecir el ganador de un enfrentamiento. Las decisiones tomadas fueron sobre:
* **Orden Cronológico de los partidos:** Se ordeno los torneos por fecha, torneo, ronda y numero de partido, asignando un identificador único y cronólogico llamado *match_id*.
* **Prevención de Fuga de Datos (Data Leakage):** Todas las variables utilizadas se calculan solo utilizando el historial de partidos anteriores de cada jugador.
* **Ingeniería de Características:** Se obtiene al recuperar el historial completo de cada jugador.

 ![Variables](./images/characteristic_of_variables.png)
---
**Partición temporal:** Nuestro modelo toma los datos de los partidos ATP del año 2000 en adelante (tope de los partidos cargados al repositorio). 
Teniendo en cuenta esto, la decisión tomada para indicar cuales serian nuestros datos de entrenamiento (train) y los de evaluación (test) fue la siguiente:
* **Entrenamiento (train):** Partidos disputados antes del 1 de enero de 2024.
* **Evaluación (test):** Partidos disputados desde del 1 de enero de 2024 en adelante.
### *Fase de Modelado*
Se realizo el uso de tres modelos de ML los cuales fueron comparados con una linea base, la cual es el Ranking ATP.
Esto se hace ya que los modelos de ML aprenden de forma diferente. 
Para identificar cual sería el modelo a utilizar se realizó una evaluación del desempeño sobre los datos de evalaución.

![metrics](./images/metrics_of_model_test.png)

![matrix_roc_curve](./images/matrix_and_roc_curve.png)

### Implementación
Tras la visualización del desempeño del modelo se realizarón algunas implementaciones dentro de las cuales entran las siguientes

#### Predicción de enfrentamientos individuales
Permite predecir el resultado de un enfrentamiento entre dos jugadores de tenis profesional.
Para la predicción del enfrentamiento se hace uso del tipo de torneo, superficie del mismo, y la cantidad de sets a disputar.
![first_prediction](./images/match_prediction.png)

#### Predicción de octavos de final de un torneo.
Para esta predicción se realizo un cuadro de 8 jugadores que para la disposición de nuestros datos son los mejores rankeados en ATP.
![second_prediction](./images/stars_tournament_predict.png)

#### Predicción de un torneo de 32 jugadores.
Este torneo fue generado aleatoriamente sin arbitriaridades, lo cual permite ver como responde el modelo ante situaciones comunes, intentando predecir de principio a final el desarrollo del torneo.
![16avos](./images/32_players_tournament_1.png)
![8avos_4tos_semis](./images/32_players_tournament_2.png)
![finals](./images/32_players_tournament_3.png)
![full_tournament](./images/tournament.png)


## Tecnologias 
* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Jupyter Notebook