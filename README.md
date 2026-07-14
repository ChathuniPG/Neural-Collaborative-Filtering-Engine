# Neural Collaborative Filtering Engine

A deep learning recommendation system implemented using TensorFlow/Keras. This project predicts user movie ratings based on user-item interaction data from the MovieLens 100k dataset.

## Project Overview

* **Goal**: Predict user movie ratings (1-5 stars) for unseen items.
* **Technique**: Neural Collaborative Filtering (NCF) utilizing embedding layers for users/movies and a multi-layer perceptron (MLP) for non-linear feature interaction.
* **Key Results**: Achieved a Test Set RMSE of **0.96**, demonstrating high generalization capability on sparse rating data.

## Tech Stack

* **Language**: Python 3.9
* **AI/ML**: TensorFlow, Keras, Scikit-learn
* **Data Processing**: Pandas, NumPy
* **Visualization**: Matplotlib, Seaborn

## Dataset

* [MovieLens 100k Dataset](https://grouplens.org/datasets/movielens/100k/)

## How to run

1. Ensure Python 3.9+ is installed.
2. Install dependencies: `pip install pandas numpy tensorflow scikit-learn matplotlib seaborn`
3. Open `CW1_w1956360_ChathuniGunasena.ipynb` in Jupyter Notebook or VS Code.
4. Run the cells sequentially.