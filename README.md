# AWMP

## 📁 Project Structure

- **`AWMP.py`**  
  Fusion model code implementing the Multi-modal Transfer Module architecture.

- **`pre_train.py`**  
  Code for performing transfer learning-based pre-training.

- **`run.py`**  
  The main file for final model training and Cox survival analysis.

- **`util.py`**  
  Utility functions and helper modules.

- **`data/`**  
  Contains datasets for various cancers: `brca`, `cesc`, `ucec`, `ov`.

- **`model/`**  
  Stores pre-trained model files.

- **`output/`**  
  Contains prediction results and evaluation metrics.

## ▶️ How to Run

### Step 1: Pretrain the Model

```bash
python pre_train.py brca
```

### Step 2: Run the Main Process

```bash
python run.py brca
```

## 💻 Environment

- **Python:** 3.10
- **PyTorch:** 2.7.1

You can create a conda environment for reproducibility:

```bash
conda create -n awmp_env python=3.10
conda activate awmp_env
pip install torch torchvision torchaudio 
```

> ℹ️ Please install other required packages as needed (e.g., numpy, pandas, lifelines, sklearn).
