# 🚧 ResViT: Hybrid ResNet50 + Vision Transformer for Road Damage Classification

<p align="center">

![Python](https://img.shields.io/badge/Python-3.10-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-2.x-red)
![Vision Transformer](https://img.shields.io/badge/Vision-Transformer-green)
![ResNet50](https://img.shields.io/badge/Backbone-ResNet50-orange)
![Dataset](https://img.shields.io/badge/Dataset-RDD2022-success)
![GPU](https://img.shields.io/badge/CUDA-Supported-brightgreen)

</p>

---

# 📌 Overview

This project presents a **hybrid deep learning architecture (ResViT)** for automatic **road damage classification**. The model combines the strong local feature extraction capability of **ResNet50** with the global contextual modeling ability of a **Vision Transformer (ViT)**.

The hybrid architecture achieves improved classification performance by leveraging both convolutional and transformer-based representations.

---

# ✨ Features

- 🚧 Hybrid **ResNet50 + Vision Transformer** architecture
- 🖼️ Automatic road damage image classification
- ⚡ Transfer learning using pretrained ResNet50
- 🎯 Multi-head self-attention for global feature learning
- 📊 Accuracy and loss visualization
- 💾 Checkpoint saving and training resume support
- 🚀 GPU accelerated training with PyTorch

---

# 🏗 Model Architecture

```text
                Input Image
                     │
                     ▼
              Image Resize (224×224)
                     │
                     ▼
           Pretrained ResNet50 Backbone
                     │
             Feature Map Extraction
                     │
                     ▼
          Flatten into Patch Sequence
                     │
                     ▼
        Transformer Encoder (Multi-Head Attention)
                     │
                     ▼
          Global Feature Representation
                     │
                     ▼
          Fully Connected Classification Head
                     │
                     ▼
          Road Damage Category Prediction
```

---

# 📂 Dataset

This project uses the **RDD2022 (Road Damage Detection 2022)** dataset.

### Dataset Structure

```
RDD2022_India_classification/
│
├── train/
├── val/
└── test/
```

---

# 🛠 Installation

```bash
pip install torch torchvision matplotlib tqdm numpy
```

---

# 📸 Data Preprocessing

Training images undergo the following transformations:

- Resize to **224 × 224**
- Random Horizontal Flip
- Random Rotation
- Color Jitter
- Image Normalization

---

# 🧠 Model Configuration

| Parameter | Value |
|-----------|-------|
| Backbone | ResNet50 (Pretrained) |
| Transformer Heads | 8 |
| Transformer Layers | 6 |
| Embedding Size | 768 |
| Optimizer | AdamW |
| Learning Rate | 1e-4 |
| Scheduler | ReduceLROnPlateau |
| Batch Size | Configurable |
| Epochs | 40 |
| Loss Function | Cross Entropy Loss |

---

# ⚙️ Training Strategy

- Transfer learning using pretrained ResNet50
- Fine-tuning of the transformer encoder
- Automatic learning rate scheduling
- Model checkpointing after each epoch
- Resume training from saved checkpoints

---

# 📊 Evaluation

The model is evaluated using:

- Classification Accuracy
- Training Loss
- Validation Loss

Training history includes:

- 📈 Training Accuracy Curve
- 📉 Validation Accuracy Curve
- 📉 Training Loss Curve
- 📉 Validation Loss Curve

---

# 📁 Project Structure

```text
ResViT/
│
├── checkpoints/
│
├── train.py
├── evaluate.py
├── inference.py
├── ResVit.ipynb
└── README.md
```

---

# 🚀 Usage

## Train

```bash
python train.py
```

---

## Resume Training

```python
checkpoint = torch.load("checkpoints/epoch_20.pth")
```

---

## Evaluate

```bash
python evaluate.py
```

---

## Predict

```bash
python inference.py
```

---

# 📈 Results

Evaluate the model using:

- Training Accuracy
- Validation Accuracy
- Test Accuracy
- Loss Curves

> Replace this section with your final experimental results.

| Metric | Score |
|--------|-------|
| Training Accuracy | XX.XX% |
| Validation Accuracy | XX.XX% |
| Test Accuracy | XX.XX% |

---

# 🔮 Future Work

- Integrate Swin Transformer backbone
- Apply attention visualization (Grad-CAM)
- Hyperparameter optimization
- Model quantization for edge deployment
- Real-time road damage detection

---

# 🧰 Technologies Used

- Python
- PyTorch
- Torchvision
- Vision Transformer
- ResNet50
- Matplotlib
- NumPy
- Google Colab

---

# 📚 Citation

If you use this project in your research, please cite the repository.

---

# ⭐ Acknowledgements

- PyTorch
- Torchvision
- Vision Transformer
- ResNet
- RDD2022 Dataset
