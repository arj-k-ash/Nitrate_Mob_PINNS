# Nitrate_Mob_PINNS
This repository evaluates the efficiency, accuracy, and computational performance of Physics-Informed Neural Networks (PINNs) against traditional Deep Learning (DL) architectures in modeling nitrate mobilization and solute transport in unsaturated soil zones.

Predicting solute transport in soil typically relies on solving the Advection-Dispersion Equation (ADE). While traditional numerical methods are computationally expensive and standard deep learning models lack physical constraints, PINNs integrate governing physical laws directly into the neural network's loss function.
The primary objective of this project is to benchmark PINNs against data-driven DL models to quantify improvements in training efficiency, data requirements, and out-of-distribution generalization.

Physical Integration: Embed the 1D/2D Advection-Dispersion Equation into the network loss function to enforce mass conservation.
Comparative Benchmarking: Evaluate PINNs against standard Multi-Layer Perceptrons (MLPs) and Long Short-Term Memory (LSTM) networks.
Efficiency Analysis: Quantify differences in computational data overhead, convergence speed, and prediction accuracy using sparse training datasets.
Environmental Modeling: Simulate nitrate leaching rates and mobilization patterns under varying soil hydraulic conductivities.
Frameworks: TensorFlow / PyTorch / DeepXDE
Scientific Computing: NumPy, SciPy, Pandas
Visualization: Matplotlib, Seaborn (for breakthrough curves and error profiles)

This Repo is a work in progress and will be updated as we go along. 
if you are interested in this work and looking for collaborative efforts please reach out to at akashok@k-state.edu
