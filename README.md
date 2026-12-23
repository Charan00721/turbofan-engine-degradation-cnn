# turbofan-engine-degradation-cnn
CNN-based recognition of late-life degradation patterns in turbofan engines using NASA C-MAPSS FD001 and FD003 datasets.
# Recognizing Late-Life Degradation Patterns in Turbofan Engines

## Project Overview

This project focuses on recognizing degradation patterns in turbofan engines using Convolutional Neural Networks (CNNs) and NASA C-MAPSS simulated engine data.

The main objective is to classify engine operating conditions into three degradation stages: Early Life, Mid Life and Late Life.

## Dataset

The project uses the NASA C-MAPSS dataset.

Dataset source: https://data.nasa.gov/dataset/cmapss-jet-engine-simulated-data

The following subsets are used:

- FD001 – Baseline CNN development.
- FD003 – Transfer learning experiment.

The dataset contains engine operating cycles, operating settings and 21 sensor measurements.

## Methodology

The implementation includes:

1. Dataset loading and exploration.
2. RUL calculation.
3. Degradation-stage classification.
4. Sensor data normalisation.
5. Sliding-window sequence preparation.
6. 1D CNN development.
7. Model training and evaluation.
8. Transfer learning from FD001 to FD003.
9. Model performance comparison.

## Models

- 1D CNN trained using FD001.
- CNN trained from scratch using FD003.
- Transfer-learning CNN using convolutional weights from FD001.

## Evaluation

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix
- Training and validation accuracy/loss curves

## Repository Structure

- notebooks/ – Complete Python implementation.
- figures/ – Generated graphs and confusion matrices.
- results/ – CSV files and evaluation results.
- models/ – Saved trained models.
- proposal.pdf – Project proposal.
- requirements.txt – Python dependencies.

## Technologies Used

- Python
- Kaggle Notebooks
- TensorFlow / Keras
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn

## Reproducibility

Download the NASA C-MAPSS dataset from the source provided above, add it to a Kaggle Notebook, and run the notebook cells in order.

The dataset paths and dependencies may need to be adjusted for other computing environments.
Zenodo DOI code- 10.5281/zenodo.25558751

## Author

Charan Kumar Nagabhushan

Nithin Manjegowda

## Acknowledgement

The NASA C-MAPSS dataset is acknowledged as the source of the simulated turbofan engine data used in this project.
