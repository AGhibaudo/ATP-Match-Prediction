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