# hybrid_movie_recommendation

# Hybrid Movie Recommendation System using PySpark and Neo4j

## Overview
This project implements a **hybrid movie recommendation system** that combines **collaborative filtering** and **content-based similarity**, and visualizes recommendations using a **graph database (Neo4j)**.

The system processes user–movie interaction data using **PySpark**, computes recommendation scores using **ALS (Alternating Least Squares)** and genre similarity, and stores the results in **Neo4j** to enable interactive graph-based exploration of similar movies.

The goal of the project is to demonstrate an end-to-end recommendation pipeline, from data ingestion and modeling to evaluation and graph visualization.

---

## Key Features
- Collaborative filtering using **PySpark ALS**
- Content-based similarity using **movie genres**
- Hybrid recommendation scoring
- Model evaluation using **RMSE**
- Graph-based visualization using **Neo4j**
- Cypher queries for similarity traversal and recommendations

---

## Dataset
- **MovieLens (ml-latest-small)** dataset
- Source: https://grouplens.org/datasets/movielens/

### Files Used
- `movies.csv` — movie metadata (title, genres)
- `ratings.csv` — user ratings data

---

## Technologies Used
- **Python**
- **PySpark (Spark MLlib)**
- **Neo4j (Aura)**
- **Cypher Query Language**
- **Google Colab**
- **Pandas**

---

## Project Files Description

| File | Description |
|----|------------|
| `Hybrid_recommender.ipynb` | Main PySpark notebook containing data processing, ALS model, evaluation, and Neo4j integration |
| `movies.csv` | Movie metadata dataset |
| `ratings.csv` | User ratings dataset |
| `cypher_queries.txt` | Cypher queries used for graph creation and recommendation queries |
| `pyspark_data_preview.png` | Screenshot of dataset preview in PySpark |
| `pyspark_rmse_output.png` | Screenshot of RMSE evaluation result |
| `neo4j_schema.png` | Neo4j schema visualization |
| `similar_movies_graph.png` | Graph visualization of similar movies |
| `hybrid_recommendation_table.png` | Tabular hybrid recommendation output |

---

## Methodology

### 1. Data Ingestion
- Ratings and movies data are loaded into PySpark DataFrames.
- Schema inference and basic validation are performed.

### 2. Collaborative Filtering
- ALS model is trained using user–movie ratings.
- Predictions are generated on a test split.
- Model performance is evaluated using **Root Mean Square Error (RMSE)**.

### 3. Content-Based Similarity
- Movie genres are used to compute similarity between movies.
- Similarity relationships are created between movies sharing common genres.

### 4. Hybrid Recommendation
- Collaborative and content-based scores are combined to generate hybrid recommendations.
- Final scores are stored as relationships in Neo4j.

### 5. Graph Visualization
- Movies and users are modeled as nodes in Neo4j.
- Relationships such as `RATED` and `SIMILAR_TO` are created.
- Cypher queries are used to visualize and explore similar movies.

---

## Results
- The ALS model achieves a **test RMSE of approximately 0.87**, indicating reasonable predictive performance.
- Graph visualizations successfully display similar movies connected via `SIMILAR_TO` relationships.
- Hybrid recommendations provide interpretable results through both tabular and graph-based views.

---

## How to Run
1. Open `Hybrid_recommender.ipynb` in Google Colab
2. Upload `movies.csv` and `ratings.csv`
3. Run all cells sequentially
4. Configure Neo4j credentials where required
5. Execute Cypher queries from `cypher_queries.txt` in Neo4j Browser

---

## Limitations
- No frontend application is deployed
- Content-based similarity is limited to genre metadata
- No deep learning embeddings are used

---

## Future Enhancements
- Add NLP-based movie embeddings
- Introduce user demographic features
- Deploy a web-based recommendation interface
- Improve hybrid weighting strategies

---

## Author
**Arnav Arora**

