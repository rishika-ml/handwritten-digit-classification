# Handwritten Digit Classification using KNN

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-orange)
![Status](https://img.shields.io/badge/Project-Completed-success)

## Overview

A beginner-friendly Machine Learning project that recognizes handwritten digits (0–9) using the K-Nearest Neighbours (KNN) classification algorithm.

The project uses the Scikit-learn Digits Dataset and demonstrates the complete Machine Learning workflow, from data preprocessing to model evaluation.

## Dataset

- Dataset: Scikit-learn Digits Dataset
- Total images: 1,797
- Image dimensions: 8 × 8 pixels
- Features: 64 pixel values
- Classes: 10 (digits 0–9)

## Tech Stack

- Python
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Project Structure

```text
handwritten-digit-classification/
│
├── notebooks/
│   └── digit_classification_knn.ipynb
│
├── results/
│   ├── knn_accuracy.png
│   └── predictions.png
│
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Machine Learning Workflow

1. Loaded the handwritten digits dataset.
2. Visualized sample digit images.
3. Prepared features (X) and labels (y).
4. Split the dataset into training (80%) and testing (20%) sets.
5. Trained KNN classifiers using different K values.
6. Evaluated model performance on unseen test data.
7. Visualized actual and predicted digits.

## Model Evaluation

Tested the following K values:

| K Value | Test Accuracy |
|---|---|
| 1 | 97.78% |
| 3 | 98.33% |
| 5 | 98.61% |
| 9 | 98.06% |

**Best K Value:** Add result

**Best Test Accuracy:** Add result%

## Results

### KNN Accuracy Comparison

![KNN Accuracy](results/knn_accuracy.png)

### Digit Predictions

See the prediction visualizations in the `results/` folder.

## How to Run

1. Clone this repository:

```bash
git clone https://github.com/YOUR_USERNAME/handwritten-digit-classification.git
```

2. Navigate to the project directory:

```bash
cd handwritten-digit-classification
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Open the notebook:

```bash
jupyter notebook
```

5. Run `notebooks/digit_classification_knn.ipynb`.

## Key Learnings

- Understanding image data as numerical pixel values.
- Features and labels in supervised learning.
- Training and testing data separation.
- K-Nearest Neighbours classification.
- Model evaluation using accuracy.
- Visualizing machine learning predictions.

## Future Improvements

- Experiment with additional classification algorithms.
- Compare KNN with Logistic Regression.
- Explore larger handwritten digit datasets.
- Develop a simple web application for digit recognition.

## Author

**Rishika Mandal**

[GitHub](https://github.com/rishika-ml) · [LinkedIn](https://www.linkedin.com/in/rishika-mandal-4b5ba5366/)
