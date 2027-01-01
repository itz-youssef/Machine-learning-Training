# Machine Learning Foundations | Regression & Classification

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

Two compact scikit-learn exercises contrasting a continuous prediction problem with multiclass classification.

| Experiment | Model | Input | Output |
|---|---|---|---|
| Salary prediction | Linear Regression | Years of experience | Estimated salary |
| Iris classification | K-Nearest Neighbors (k=3) | Sepal/petal measurements | Flower species |

The regression uses a small in-notebook example; the classification loads the built-in Iris dataset, uses an 80/20 train/test split with seed 42, trains KNN and predicts a new example. The recorded Iris accuracy is **100% on that single split**.

## Reproduce the experiment

1. Clone this repository and open [`Machine.ipynb`](Machine.ipynb) in Jupyter or a hosted notebook environment.
2. Install the dependencies (prefer a fresh virtual environment):

   ```bash
   pip install numpy scikit-learn jupyter
   ```
3. No separate dataset download is required.
4. Run the notebook from top to bottom.

## Interpretation and limitations

This is a foundational exercise, not a salary forecasting service or evidence of perfect generalization. A small test split is sensitive to selection and random seed.
