Massive MIMO AI Planner: Spectral Efficiency Predictor 📡🤖
📝 Overview
This project presents an intelligent simulation for 5G Massive MIMO systems. It uses a Deep Learning approach to predict the Spectral Efficiency (SE) of users based on their real-world geographic coordinates in El Mukkatam, Cairo.

The system bridges the gap between complex mathematical electromagnetic simulations and real-time AI-based predictions.

🚀 Key Features
Real-World Data: Uses GIS data extracted from OpenStreetMap (map.xml) for El Mukkatam district.

Massive MIMO Simulation: Simulates a Base Station with 128 Antennas using Shannon's Capacity laws.

Deep Learning Engine: Implements an Artificial Neural Network (ANN) with multiple hidden layers to learn signal patterns.

High Accuracy: Achieves over 99% accuracy compared to traditional mathematical models.

Instant Prediction: Provides real-time SE values for any (X, Y) coordinate in the area.

🛠️ System Architecture
Data Extraction: Processing .xml map data into coordinate nodes.

Channel Modeling: Applying Path Loss and SNR calculations for 128 antennas.

AI Training: Training a multi-layer perceptron using the Adam Optimizer.

Validation: Comparative analysis between Ground Truth (Math) and AI Predictions.

📊 Results & Visualization
The project generates several key visualizations:

Heatmaps: Showing the spectral efficiency distribution across El Mukkatam.

Learning Curves: Demonstrating the rapid convergence of the AI model.

Comparison Charts: Validating AI predictions against mathematical calculations.

💻 Technologies Used
Python (Core Logic)

TensorFlow / Keras (Deep Learning)

Matplotlib & Seaborn (Data Visualization)

Pandas & Numpy (Data Processing)
