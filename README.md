
# LaserSense Mini

### Numerical Time-Series Analysis and Sensor Fusion for Simulated Laser Manufacturing Monitoring


## Project Overview

LaserSense Mini is a Python-based scientific computing project investigating numerical time-series analysis, signal filtering, constrained optimisation and multimodal sensor fusion in the context of simulated laser manufacturing monitoring.

The project investigates whether combining noisy optical and acoustic sensor measurements can improve the estimation of an underlying manufacturing process state.

## Research Objectives

- Generate synthetic manufacturing sensor signals.
- Investigate measurement noise and time-series behaviour.
- Implement numerical signal filtering.
- Develop a weighted multimodal sensor fusion model.
- Determine optimal sensor weights through numerical optimisation.
- Evaluate predictive performance using chronological training and testing datasets.

## Mathematical Methodology

### 1. Reference Process State

The simulated reference signal is defined as:

$$
x(t)=1+0.15\sin(2\pi \cdot 0.1t)
$$

The simulation consists of 200 samples over a 20-second interval, with a sampling interval of 0.1 seconds.

### 2. Sensor Measurement Model

$$
s_i(t)=x(t)+\epsilon_i(t)
$$

Independent Gaussian measurement noise is introduced into two synthetic sensor channels:

| Sensor | Noise standard deviation |
|---|---:|
| Optical | 0.06 |
| Acoustic | 0.10 |

### 3. Signal Filtering

A five-sample moving-average filter is applied to reduce measurement noise.

### 4. Weighted Sensor Fusion

$$
\hat{x}(t)=ws_{\mathrm{opt}}(t)+(1-w)s_{\mathrm{ac}}(t)
$$

The sensor signals in this equation represent the filtered measurements.

### 5. Constrained Numerical Optimisation

The optimal fusion weight is determined by minimising the mean squared error:

$$
\min_{0\leq w\leq1}
\frac{1}{N_{\mathrm{train}}}
\sum_{i\in\mathrm{train}}
(\hat{x}_i-x_i)^2
$$

The first 70% of the samples are used for optimisation, while the remaining 30% are reserved for testing.

## Numerical Results

### Optimal Sensor Fusion Weights

| Sensor | Optimised weight |
|---|---:|
| Optical | 78.34% |
| Acoustic | 21.66% |

### Test-Set Performance

| Method | RMSE |
|---|---:|
| Filtered optical sensor | 0.0266 |
| Filtered acoustic sensor | 0.0489 |
| Equal-weight sensor fusion | 0.0255 |
| Optimised sensor fusion | **0.0215** |

Optimised sensor fusion achieved an approximately **19.2% reduction in RMSE** compared with the filtered optical sensor.

These results demonstrate the potential benefits of numerical optimisation and weighted sensor fusion within the investigated synthetic example.

## Scientific Computing Methods

- Numerical time-series analysis
- Gaussian noise modelling
- Moving-average filtering
- Multimodal sensor fusion
- Constrained scalar optimisation
- Mean squared error minimisation
- Root mean square error evaluation
- Chronological training and testing
- Scientific visualisation

## Repository Structure

    lasersense-mini/
    ├── figures/
    ├── LaserSense_Mini_Overleaf_Paper/
    ├── LaserSense_Mini.ipynb
    ├── LaserSense_Mini.ipynb.html
    ├── LaserSense_Mini_Paper.pdf
    ├── LaserSense_Mini_Presentation.pdf
    └── README.md

## Project Documentation

- [Computational Notebook](LaserSense_Mini.ipynb)
- [Scientific Paper](LaserSense_Mini_Paper.pdf)
- [Scientific Presentation](LaserSense_Mini_Presentation.pdf)
- [Scientific Figures](figures/)
- [LaTeX Source](LaserSense_Mini_Overleaf_Paper/)

## Potential Research Applications

- Intelligent manufacturing
- Laser process monitoring
- Multimodal sensing
- Industrial signal processing
- Manufacturing quality monitoring
- Data-driven process modelling
- Industrial digital twins
- Adaptive manufacturing control

## Scientific Limitations

This project is an academic numerical investigation based entirely on synthetic sensor signals.

The reference state is not a physically validated laser-material interaction model, and the sensor signals are not experimentally measured optical or acoustic data.

The results therefore demonstrate numerical methods rather than validated industrial monitoring performance.

## Future Research Directions

- Experimental multimodal sensor integration
- Frequency-domain and time-frequency analysis
- Kalman filtering and state estimation
- Bayesian sensor fusion
- Physics-informed machine learning
- Uncertainty quantification
- Real-time manufacturing process monitoring
- Adaptive process control

These directions represent potential extensions rather than implemented methods.


