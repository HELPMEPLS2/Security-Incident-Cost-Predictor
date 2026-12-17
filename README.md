# Security-Incident-Cost-Predictor
Our project aims to build a simple AI model that estimates the financial cost of a cybersecurity incident. Instead of making a guess based on only one factor, the model uses six features about an incident. The final goal is to enter these features into the model and predict an estimated cost (in US dollars).

A Python notebook for an AI and Cybersecurity project (`CSIT375`) that generates a reproducible synthetic security incident dataset, validates data integrity, and explores how incident impact factors relate to total incident cost.

## Overview
- **Records Generated:** 1,500 synthetic incidents (`seed = 42`)
- **Cost Calibration:** Scaled (`1.1421` multiplier) to a `$7,640,000` mean cost benchmark, with symmetric Gaussian noise (`noise_fraction = 0.15`) and a `$50,000` minimum cost floor (`cost` column)
- **Validation & EDA:** Automated dataset quality checks plus 2x3 scatter plots with linear fit lines (`scatter_plot.png`) comparing each feature against incident `cost`



## Tools Used
- **Python 3** (Google Colab)
- **NumPy** & **Pandas**
- **Matplotlib**

## How to Run
https://colab.research.google.com/drive/12SYNAu3TUx7f485F-0e0oieN_9rBH9Oe?usp=sharing
1. Open `CSIT375_Assignment.ipynb` in Google Colab or run it locally with `numpy`, `pandas`, and `matplotlib` installed.
2. Run the cells in order to generate the dataset, verify the acceptance checks, and plot feature-versus-cost relationships.
