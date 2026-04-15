# RF Valid vs Spoof Classification

This project implements a deep learning pipeline to classify RF signals as **valid** or **spoofed** using a convolutional neural network (CNN).

---

## Overview

- **Valid data** is generated externally using the NAML 2026 workflow  
- **Spoofed data** is generated using a custom pipeline (TorchSig + synthetic RF modeling)  
- Signals are converted to spectrogram images and used for classification  

---

## Repository Structure

rf-valid-vs-spoof-classification/
├── generate_spoof_dataset.py
├── train_valid_vs_spoof.py
├── README.md
├── requirements.txt

---

## Dataset Structure

data/
└── valid_spoof_cls/
    ├── train/
    │   ├── valid/
    │   └── spoofed/
    ├── val/
    │   ├── valid/
    │   └── spoofed/
    └── test/
        ├── valid/
        └── spoofed/

---

## Dataset Note

- The valid dataset is generated using the **NAML 2026 workflow** (external source)  
- This repository does **not include any dataset files**  
- This repository includes only:
  - Spoof generation code  
  - Training and evaluation pipeline  

---

## Installation

pip install -r requirements.txt

---

## Usage

### 1. Prepare valid data

Place valid samples in:

data/valid_spoof_cls/{train,val,test}/valid/

---

### 2. Generate spoof data

python generate_spoof_dataset.py

---

### 3. Train and evaluate

python train_valid_vs_spoof.py

---

## Results

The model is evaluated using:
- Classification report (precision, recall, F1-score)  
- Confusion matrix  
- Training and validation curves  

---

## Technologies

- Python  
- PyTorch  
- TorchVision  
- TorchSig  
- NumPy  
- Matplotlib  
- Scikit-learn  

---

## Notes

- Dataset files are excluded due to size and ownership constraints  
- Update file paths based on your environment  

---

## License

For research and educational use only.