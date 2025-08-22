# Black-Hole-Simulator
Simulate black hole orbits using Schwarzschild metric. Trains Physics-Informed Neural Network (PINN) for geodesic equations and Convolutional Neural Network (CNN) with attention for mass prediction from lensing images. Achieves 99.97% accuracy in mass estimation. Ideal for astrophysics and ML.


# Warp space-time in code! 
This project simulates particle orbits around black holes, generates datasets, trains a Physics-Informed Neural Network (PINN) to learn geodesic equations, and a cutting-edge CNN with attention mechanisms to predict black hole masses from lensed images. Perfect for astrophysics enthusiasts, ML practitioners, or internship applications in space tech.
Inspired by general relativity, it combines physics simulations with AI, achieving 99.97% accuracy in mass prediction. 

# Key Features:
- Physics Simulation: Model particle orbits using Schwarzschild metric and numerical integration.
- Dataset Generation: Create multi-mass trajectories (0.5–10 solar masses) with 30 orbits each, saved as CSVs.
- PINN Architecture: Physics-Informed Neural Network to learn and enforce geodesic equations.
- CNN Architecture: Advanced model with convolutions, attention layers, and dense networks for image-based mass regression.
- Evaluation Suite: R² scoring, error analysis, and visualizations (e.g., trajectory plots, prediction distributions).
- Results: R² = 0.9997 | Mean Error = 1.61% | 98.8% predictions within 10% accuracy.

# Installation:
Clone the repo:
- git clone https://github.com/Alibek-07/black-hole-simulator.git
- cd Black-Hole-Simulator
  
# Install dependencies:
- pip install -r requirements.txt
- For GPU support, install PyTorch with CUDA:
- pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121

# Open the Jupyter notebook:
- Jupyter notebook Black_hole_simulator.ipynb

# Usage
- Run the notebook cells sequentially:
- Cells 1-5: Setup, simulation, PINN dataset, architecture, and training.
- Cells 7+: CNN dataset generation, architecture, training, and evaluation.
- Customize masses or orbits in the simulator class or generation functions.
- Main pipeline (Cell 15) executes the CNN workflow; run earlier cells for PINN.
- Outputs: CSV datasets in /data, models saved as .pth, plots displayed inline.
  
# Example output:
- SUCCESS! Unique black hole CNN project is ready!
- R² Score: 0.999691
- Mean Error: 1.61%

# Results & Visualizations:
- PINN: Learns orbit dynamics with physics-constrained loss.
- CNN: High-accuracy mass predictions with radial profiles and error distributions. See notebook for interactive figures and detailed evaluations.

# Contributing:
- Fork, PR, or open issues! Let's explore more relativity.

# License
MIT License – Free to use, modify, and share.

# Contact
GitHub: Alibek-07
Email: alibekd0725@gmail.com
