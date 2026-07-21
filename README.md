# Vision Transformer (ViT) From Scratch using PyTorch

> A PyTorch implementation of the Vision Transformer (ViT) architecture for handwritten digit classification on the MNIST dataset.

---

# Project Overview

This project implements the core components of the Vision Transformer (ViT) architecture using PyTorch without relying on any pre-built Vision Transformer models.

The objective of this project was to understand how transformer-based architectures process images by implementing the major building blocks manually and training the model on the MNIST handwritten digit dataset.

This project is part of my learning journey in Computer Vision and Transformers before moving towards Self-Supervised Learning, Vision-Language Models (VLMs), and Vision-Language-Action (VLA) models.

---

# Features

- Patch Embedding using Conv2D
- Learnable CLS Token
- Learnable Positional Embeddings
- Transformer Encoder Blocks
- Multi-Head Self Attention (using PyTorch's `nn.MultiheadAttention`)
- Layer Normalization
- Feed Forward Network (MLP)
- Residual Connections
- Classification Head
- Complete Training Pipeline
- Validation Pipeline
- Training & Validation Visualizations
- Sample Predictions

---

# Repository Structure

```
Vision-Transformer-From-Scratch/

│── vision_transformer_from_scratch.ipynb
│── README.md
│── requirements.txt
│── LICENSE

└── images/
    │── architecture.png
    │── training_loss.png
    │── training_accuracy.png
    │── validation_loss.png
    │── validation_accuracy.png
    └── sample_predictions.png
```

---

# Dataset

**Dataset:** MNIST Handwritten Digits

Dataset Statistics

- Training Images: 60,000
- Test Images: 10,000
- Classes: 10
- Image Size: 28 × 28

---

# Model Architecture

```
Input Image
      │
      ▼
Patch Embedding
      │
      ▼
CLS Token
      │
      ▼
Positional Embedding
      │
      ▼
Transformer Encoder × 4
      │
      ▼
MLP Classification Head
      │
      ▼
Predicted Class
```

---

# Hyperparameters

| Hyperparameter | Value |
|----------------|------:|
| Patch Size | 7 × 7 |
| Number of Patches | 16 |
| Embedding Dimension | 96 |
| Attention Heads | 12 |
| Transformer Encoder Blocks | 4 |
| MLP Hidden Dimension | 128 |
| Batch Size | 64 |
| Learning Rate | 0.001 |
| Optimizer | Adam |
| Loss Function | CrossEntropyLoss |
| Epochs | 5 |

---

# Results

| Metric | Value |
|---------|------:|
| Training Accuracy | **98.19%** |
| Validation Accuracy | **97.67%** |
| Validation Loss | **0.0788** |

---

# Training Loss

![Training Loss](images/training_loss.png)

---

# Training Accuracy

![Training Accuracy](images/training_accuracy.png)

---

# Validation Loss

![Validation Loss](images/validation_loss.png)

---

# Validation Accuracy

![Validation Accuracy](images/validation_accuracy.png)

---

# Sample Predictions

![Sample Predictions](images/sample_predictions.png)

---

# Technologies Used

- Python
- PyTorch
- Torchvision
- Matplotlib
- NumPy
- Google Colab

---

# Running the Project

1. Download this repository as a ZIP file.
2. Extract the project folder.
3. Install the required Python libraries.

```
pip install -r requirements.txt
```

4. Open `vision_transformer_from_scratch.ipynb` in Google Colab or Jupyter Notebook.
5. Run all notebook cells in order.

---

# What I Learned

This project helped me understand:

- Vision Transformer architecture
- Image Patch Embedding
- CLS Token
- Positional Embeddings
- Transformer Encoder Blocks
- Multi-Head Self Attention
- Residual Connections
- Layer Normalization
- PyTorch model development
- Training and validation workflow
- Performance visualization

---

# Current Limitations

- Uses PyTorch's built-in `nn.MultiheadAttention` module instead of a custom implementation.
- Trained only on the MNIST dataset.
- No data augmentation or attention visualization.

---

# Future Improvements

- Implement Multi-Head Self Attention completely from scratch
- Train on CIFAR-10 and CIFAR-100
- Add attention map visualization
- Save model checkpoints
- Add TensorBoard logging
- Compare ViT with CNN architectures
- Experiment with different patch sizes and embedding dimensions

---

# References

- Dosovitskiy et al., *An Image is Worth 16×16 Words: Transformers for Image Recognition at Scale* (2021)
- PyTorch Documentation
- MNIST Dataset

---

# Author

**Aneesh Koti**

Computer Science Student

Interested in:

- Computer Vision
- Vision Transformers
- Vision-Language Models
- Embodied AI
- Deep Learning Research

GitHub: https://github.com/aneeshkoti