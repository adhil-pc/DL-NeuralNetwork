🧠 DL-NeuralNetwork

A hands-on Deep Learning repository focused on understanding the mathematical foundations of neural networks—covering activation functions and building and training a neural network from scratch in Python.

📂 Repository Structure

Show Code
Download diagram SVG

📘 Notebooks Overview


1. activation.ipynb — Activation Functions

Explores how non-linearity enables neural networks to learn complex patterns, covering:
• Common Activation Functions: Sigmoid, Tanh, ReLU, Leaky ReLU, and Softmax.
• Mathematical Formulations & Derivatives: Forward pass equations and their gradients used during backpropagation.
• Visualizations & Behavior: Plotting function curves and examining issues like vanishing gradients and dying ReLUs.

2. NN_training.ipynb — Neural Network from Scratch

Implements the complete end-to-end training pipeline without relying on high-level deep learning abstractions:
• Parameter Initialization: Setting up weights and biases across layers.
• Forward Propagation: Computing weighted sums and applying activation functions layer by layer.
• Loss Computation: Measuring prediction error (e.g., MSE / Cross-Entropy).
• Backpropagation: Computing gradients using the chain rule.
• Gradient Descent: Updating weights and biases iteratively across epochs to minimize loss.

🛠️ Tech Stack

• Language: Python 3.x
• Core Libraries: NumPy, Matplotlib
• Environment: Jupyter Notebook

🚀 Getting Started

1. Clone the repository:bash
git clone https://github.com/adhil-pc/DL-NeuralNetwork.git
cd DL-NeuralNetwork
Use code with caution.
2. Install dependencies:bash
pip install numpy matplotlib jupyter
Use code with caution.
3. Launch Jupyter Notebook:bash
jupyter notebook
Use code with caution.
Open activation.ipynb first to review activation functions, followed by NN_training.ipynb to run the full training loop.

🎯 Key Takeaways

• Why non-linear activation functions are essential beyond simple linear transformations.
• How matrix operations power forward and backward passes efficiently.
• How learning rate, initialization, and epochs directly affect convergence and loss reduction.
