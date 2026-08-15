# 6009CMD_ANN_UPDATED

<<<<<<< HEAD
This repository is the final and actively maintained version of my 6009CMD coursework project.


## Project Overview

This project investigates short-term vehicle speed prediction using highway traffic trajectory data and compares two model development approaches:

- Part A: Human-guided ANN model (TensorFlow/Keras)
- Part B: GenAI-assisted ANN model (PyTorch)
- Part C: Critical comparison of Parts A and B

The prediction target is future vehicle speed approximately 2 seconds ahead.

## Case Study

The case study uses a reduced version of the NGSIM highway trajectory dataset.

- Target variable: `Future_Speed`
- Forecast horizon: 20 time steps (about 2.00 seconds)
- Example feature types: current speed, acceleration, headway, lane information, and position

## Repository Structure

```text
6009CMD_ANN_UPDATED/
|- data/
|  |- reduced_vehicles.csv
|  |- preprocessed_data.csv
|  |- vehicle_split.npz
|- eda/
|  |- eda.ipynb
|  |- figures_eda/
|  |- outputs_eda/
|- partA/
|  |- model_partA.ipynb
|  |- figures_partA/
|  |- outputs_partA/
|- partB/
|  |- model_partB.ipynb
|  |- figures_partB/
|  |- outputs_partB/
|- partC/
|  |- partC_comparsion.ipynb
|  |- figures_partC/
|  |- outputs_partC/
|- Video Project 2.mp4
|- README.md
```

## Requirements

- Python 3.10 or newer
- Jupyter Notebook or VS Code with Jupyter extension

Main Python packages:

- numpy
- pandas
- matplotlib
- scikit-learn
- tensorflow
- torch

## Setup

Run from the repository root:

```powershell
python -m venv .venv
.\.venv\Scripts\activate
python -m pip install --upgrade pip
pip install numpy pandas matplotlib scikit-learn tensorflow torch notebook
```

In VS Code, select the `.venv` interpreter as your notebook kernel.

## How To Run

Run the notebooks in this order:

1. `eda/eda.ipynb`
2. `partA/model_partA.ipynb`
3. `partB/model_partB.ipynb`
4. `partC/partC_comparsion.ipynb`

For each notebook, run all cells from top to bottom.

## Expected Outputs

Outputs are saved into:

- `eda/outputs_eda/` and `eda/figures_eda/`
- `partA/outputs_partA/` and `partA/figures_partA/`
- `partB/outputs_partB/` and `partB/figures_partB/`
- `partC/outputs_partC/` and `partC/figures_partC/`

Key artifacts include metrics files, training history files, prediction files, and comparison results.

## Notes

- On native Windows, TensorFlow GPU support may be unavailable for TensorFlow >= 2.11, so CPU training is expected unless using WSL2 or DirectML.
- video : https://github.coventry.ac.uk/aktarr4/6009CMD_ANN_UPDATED/blob/main/Video%20Project%202.mp4





