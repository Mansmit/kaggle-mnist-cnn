# Kaggle MNIST CNN

This repository contains a Jupyter Notebook for solving the classic MNIST handwritten digit recognition problem using a Convolutional Neural Network (CNN) in Python, with Keras and TensorFlow.

## Features

- Data loading and preprocessing from CSV files (`train_mnist.csv`, `test_mnist.csv`)
- Visual exploration of the dataset
- Train/test split and class distribution analysis
- CNN model definition using Keras
- Model training with accuracy and loss tracking
- Model evaluation (accuracy, precision, recall, ROC AUC, confusion matrix)
- Prediction on test set for Kaggle submission

## Requirements

- Python 3.x
- Jupyter Notebook
- pandas, numpy, matplotlib, seaborn
- scikit-learn
- keras, tensorflow

## Usage

1. Clone the repository:
   ```bash
   git clone https://github.com/Mansmit/kaggle-mnist-cnn.git
   ```
2. Place the datasets (`train_mnist.csv`, `test_mnist.csv`) in the repository folder.
3. Open and run `Kaggle_MNIST.ipynb` in Jupyter Notebook.

## Results

- Achieves >99% accuracy on test set.
- Generates predictions suitable for Kaggle submission.

## Author

[Mansmit](https://github.com/Mansmit)

---

Feel free to open issues or contribute via pull requests!