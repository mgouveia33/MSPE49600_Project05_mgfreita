# Project 5: Motec Braking Analysis and Brake Bias Optimization 

Author: Maico Freitas

Course: MSPE9600, Data Analytics for Motorsports 

## Overview 

This project analyzes three braking events from MoTeC telemetry, estimates axle load transfer, and uses Gaussian process regression with expected improvement to study front brake bias in a simplified braking simulator.


## Source Telemetry

The analysis uses Lap 10 of the MoTeC sample log 20170407-1005900.ld at Highlands Motorsport Park. 

## Run the notebook

1. Keep `mgfreita_pr05_notebook.ipynb`, `braking_simulator.py`, the MoTeC telemetry CSV, and both MoTeC screenshots together in the repository root.
2. Install the dependencies in the Python environment used by the notebook:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Open the notebook in a Jupyter-compatible environment. Set its working directory to the repository root, restart the kernel, and run all cells from top to bottom.

## Main results

MoTeC telemetry from braking event E3 was used toset the entry and exit speeds for the brake simulator. A Gaussian process (GP) was fitted to the simulated braking distances, and expected improvement selected five additional bias settings to evaluate.

The final GP recommended 66.9% front brake bias and predicted a braking distance of 71.72 m. The simulator confirmed 71.80 m, about 5.08 m shorter than the 63% baseline at nominal grip. At lower grip, the same setting took 7.59 m longer than the baseline. The results support controlled follow-up testing and show why the recommendation depends on friction grip.


## Acknolwedgements
The MoTeC sample log and reference braking evaluator were provided through the course materials. ChatGPT assisted with Python code for formatting tables and generating the evaluation log CSV file.
