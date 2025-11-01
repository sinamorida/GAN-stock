# GAN for Stock Price Modeling

A Jupyter notebook project implementing a Generative Adversarial Network (GAN) for analyzing and generating synthetic stock price data.

## Installation

1. Clone the repository.
2. Install dependencies: `pip install -r requirements.txt`

## Usage

1. Place stock data in `data/main_data.xlsx`.
2. Open `notebooks/gan.ipynb` in Jupyter Notebook.
3. Run the cells to train the GAN model and generate data.

## Features

- Loads historical stock data from Excel files
- Implements GAN architecture using TensorFlow/Keras
- Trains generator and discriminator networks
- Generates synthetic stock price sequences

## Requirements

- Python 3.7+
- TensorFlow 2.x
- Pandas
- NumPy
- Jupyter Notebook