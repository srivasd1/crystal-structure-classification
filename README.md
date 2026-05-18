# Crystal Structure Classication using PyTorch

This project uses a neural network built in PyTorch to classify crystal structures into:
- FCC (Face-Centered Cubic)
- BCC (Body-Centered Cubic)
- HCP (Hexagonal Close-Packed)

The model is trained on atomic features and predicts crystal structure types.

---

##Dataset

- Input: Atomic features (e.g., atomic number and other engineered features)
- Output: Crystal structure class (FCC, BCC, HCP)
- Split:
  - 70% Training
  - 10% Validation
  - 20% Testing

---

##Model Architecture

A simple fully connected neural network:

- Linear layer → ReLU
- Linear layer → ReLU
- Linear layer → Output (3 classes)

Loss function: CrossEntropyLoss  
Optimizer: Adam

---

##Results

- Training accuracy: ~100%
- Test accuracy: ~0.70

> Note: Some generalization gap observed due to small dataset size or preprocessing limitations.

---

##Installation

Install dependencies:

```bash
pip install -r requirements.txt
