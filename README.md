# Handwritten Digit Classification (PyTorch CNN)

This project implements a Convolutional Neural Network (CNN) using PyTorch for classifying handwritten digits from the **MNIST dataset**. The model is designed for robust inference on individual images after a short training run.

## Project Structure

* **`torchnn.py`**: The main script containing the model definition, training loop, saving/loading logic, and an inference block.
* **`model_state.pt`**: The trained model weights (generated after running `torchnn.py`).
* **`data/`**: Directory created by PyTorch to store the MNIST dataset upon first run.

## Setup and Installation

### 1. Prerequisites

Ensure you have **Python 3.7+** installed. If you are using a virtual environment (`env/`), please activate it first.

### 2. Install Dependencies

Install the necessary Python packages, including PyTorch.
