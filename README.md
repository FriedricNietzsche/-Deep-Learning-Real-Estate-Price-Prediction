# Deep Learning for Real Estate Price Prediction

A comprehensive machine learning project that uses deep neural networks to predict real estate prices based on various property features.

## Overview

This project implements a deep learning model using TensorFlow/Keras to predict real estate prices. The model analyzes property characteristics and market data to provide accurate price predictions. The project is structured as a step-by-step learning experience with multiple tasks covering the entire machine learning pipeline.

## Project Structure

The project is organized into 7 main tasks:

1. **Task #1**: Understand the Problem Statement and Business Case
2. **Task #2**: Import Libraries and Datasets
3. **Task #3**: Perform Data Visualization
4. **Task #4**: Perform Data Cleaning and Feature Engineering
5. **Task #5**: Train a Deep Learning Model with Limited Number of Features
6. **Task #6**: Evaluate Trained Deep Learning Model Performance
7. **Task #7**: Train and Evaluate a Deep Learning Model with Increased Number of Features

## Dataset

- **File**: `realestate_prices.csv`
- **Features**: 7 input features including property characteristics
- **Target**: Real estate price prediction

## Model Architecture

- **Type**: Sequential Neural Network
- **Input Layer**: 7 features
- **Hidden Layers**: 3 dense layers (100, 100, and 200 neurons respectively with ReLU activation)
- **Output Layer**: 1 neuron (linear activation for regression)

## Requirements

- Python 3.x
- TensorFlow/Keras
- Pandas
- NumPy
- Scikit-learn
- Matplotlib/Seaborn (for visualization)

## Usage

1. Install required packages:
   ```bash
   pip install tensorflow pandas numpy scikit-learn matplotlib seaborn
   ```

2. Open the Jupyter notebook:
   ```bash
   jupyter notebook Deep_Learning_for_Real_Estate_Price_Prediction.ipynb
   ```

3. Run all cells to train the model and make predictions

## Model Training

- **Epochs**: 100
- **Batch Size**: 50
- **Validation Split**: 20%
- **Loss Function**: Mean Squared Error
- **Optimizer**: Adam (default)

## Results

The model provides predictions for real estate prices based on the input features, with performance metrics displayed in the notebook.
