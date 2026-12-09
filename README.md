# Lab 2b – Machine Learning Techniques

## Overview

This project was developed as part of Advanced Task a) of the Artificial Intelligence coursework at Coventry University.

The objective is to predict student academic outcomes using a Random Forest classifier.

## Dataset

The project uses the Predict Students' Dropout and Academic Success dataset from the UCI Machine Learning Repository, containing 4,424 records and 36 features.

Target classes:
- Dropout
- Enrolled
- Graduate

Dataset source: https://doi.org/10.24432/C5MC89

Dataset authors: Realinho, V., Vieira Martins, M., Machado, J. and Baptista, L. (2021).

Dataset licence: CC BY 4.0.

## Methodology

- Data preprocessing using One-Hot Encoding
- Stratified 80/20 training and testing split
- Random Forest classification
- Model evaluation using accuracy, precision, recall, F1-score and ROC-AUC
- Confusion matrix and ROC curve visualisation

## Installation

Install the required dependencies:

`pip install -r requirements.txt`

## Usage

Open `lab-2b.ipynb` in Jupyter Notebook or Visual Studio Code and run all cells sequentially.