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