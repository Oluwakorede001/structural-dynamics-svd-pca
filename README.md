# Homework 1: Extracting Structural Dynamics Using SVD and PCA

This project studies the motion of a structural system using data collected from fixed cameras and drones.

The main goal is to use Singular Value Decomposition (SVD), which is closely related to Principal Component Analysis (PCA), to identify the true direction of motion of the structure.

## Project Description

Two datasets are analyzed:

1. Fixed camera data  
   This dataset is treated as noise-free. It is used to understand the true motion of the structure.

2. Drone data  
   This dataset contains noise. It is used to study how measurement noise affects the results and how filtering can improve the signal.

Each camera or drone records motion in three directions: x, y, and z. Since there are four devices, each dataset contains 12 measurement columns.

## What the Project Does

The project:

- Centers and scales the measured data
- Applies SVD/PCA to identify the dominant motion direction
- Finds the true dimensionality of the structural motion
- Studies displacement along the principal directions
- Estimates maximum displacement, initial displacement, velocity, period, and frequency
- Compares noise-free fixed camera data with noisy drone data
- Applies a low-pass filter to reduce drone measurement noise
- Summarizes the main physical results from the analysis

## Main Results

The analysis shows that the structure mainly moves in one dominant direction.

From the fixed camera data:

- True dimensionality: 1
- Maximum displacement: about 0.400 m
- Initial displacement: about 0.216 m
- Initial velocity: about -2.914 m/s
- Period: about 1.0 s
- Frequency: about 1.0 Hz

From the drone data:

- The main motion is still visible
- Noise introduces extra small components
- Low-pass filtering improves the displacement signal
- The mean peak displacement is about 0.4198 m with a standard deviation of about 0.0145 m

## Files in This Repository

- `Report.pdf`  
  Final report explaining the project, method, results, plots, and conclusions.

- `Drone_data.ipynb`  
  Jupyter notebook for analyzing the drone dataset.

- `fixed_data.ipynb`  
  Jupyter notebook for analyzing the fixed camera dataset.

- `Drone_data.html` and `fixed_data.html`  
  HTML versions of the notebooks, useful for viewing the work without running the code.

## Tools Used

- Python
- JupyterLab
- NumPy
- Matplotlib
- SciPy
- SVD/PCA

## Conclusion

SVD/PCA is useful for identifying the main motion of a structure from measurement data. The fixed camera data clearly shows that the system moves in one direction. The drone data contains noise, but the main motion can still be identified, especially after applying a low-pass filter.