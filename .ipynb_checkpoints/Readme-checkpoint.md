# Fast Accurate Symbolic Empirical Representation Of Histograms (FASEROH)- TEST

## Project Overview

This project implements a sequence-to-sequence deep learning system that learns to generate **Taylor expansions of functions automatically**.

The goal of the project is to translate a symbolic mathematical function into its **Taylor series expansion up to the fourth order** using deep learning models.

Two deep learning architectures were explored:

- LSTM Seq2Seq
- Transformer Seq2Seq

The system treats symbolic mathematics as a **sequence-to-sequence translation problem**, similar to neural machine translation.

Input sequence → symbolic function  
Output sequence → Taylor expansion

---
## Project Resources

| Resource | Description | Link |
|--------|-------------|------|
| Dataset Generation | Generates symbolic functions and Taylor expansions | [Dataset Notebook](./Dataset_Generation.ipynb) |
| Data Preprocessing | Tokenization, vocabulary building, padding | [Preprocessing Notebook](./Preprocessing_Dataset.ipynb) |
| Model Training | LSTM and Transformer models | [Training Notebook](./LSTM_and_Transformer.ipynb) |
| Processed Dataset | Final encoded dataset | [preprocessed_data.csv](./preprocessed_data.csv) |
| Vocabulary Mapping | Token to ID mapping | [vocab.pkl](./vocab.pkl) |

---

## Project Pipeline

The overall workflow of the project is shown below:

![Project Pipeline](figures/pipeline.png)

Steps followed in the project:

1. Generate dataset using **SymPy**
2. Compute **Taylor expansions up to fourth order**
3. Tokenize symbolic expressions
4. Build vocabulary
5. Convert tokens to numerical IDs
6. Pad sequences
7. Train sequence-to-sequence models
8. Evaluate predictions

---

## Dataset Generation

Functions were generated using the **SymPy library**.

The dataset includes functions from multiple families:

- sin(ax)
- cos(ax)
- exp(ax)
- log(1 + ax)
- polynomial functions
- 
|  |  |
|--------|-------------|
| Taylor expansions were computed using the SymPy series function: |`sympy.series(f, x, 0, 5).removeO()` |
| Dataset size | `12000 samples` |
| Each sample contains | `Function → symbolic function`  `Taylor Expansion → expansion up to fourth order`

Example:
|  | Example |
|--------|-------------|
| Functioncos | (3.08*x) |
| Taylor Expansion | 3.749*x**4 − 4.743*x**2 + 1 |

---

## Data Preprocessing

The following preprocessing steps were applied:

1. Tokenization of symbolic expressions
2. Creation of a vocabulary mapping
3. Addition of special tokens:
   - `<START>`
   - `<END>`
   - `<PAD>`
4. Conversion of tokens to integer IDs
5. Padding sequences to equal length

This allowed symbolic expressions to be used as input for neural networks.

---

## Models Implemented

### 1. LSTM Seq2Seq Model

The first model implemented was a **sequence-to-sequence LSTM architecture**.

Architecture:

Encoder LSTM → Decoder LSTM → Linear Layer

Training configuration:
| | |
|--------|-------------|
| Embedding size | 256 | 
| Hidden size | 512 |   
| Epochs | 30 |  
| Optimizer | Adam |  
| Loss function | CrossEntropyLoss |


| | |
|--------|-------------|
| Input Example | cos(3.08*x) |
| Target Output | 3.749*x**4 − 4.743*x**2 + 1 |

---

### 2. Transformer Seq2Seq Model

The second model implemented was a **Transformer architecture**.

Advantages of Transformer models:

- Uses self-attention
- Captures long-range dependencies
- Performs better on sequence translation tasks

Architecture components:
| |
|--------|
| Embedding layer | 
| Transformer encoder |  
| Transformer decoder  |
| Linear output layer |

---

## Results

| Model | Epochs | Training Loss | Token Accuracy |
|------|------|------|------|
| LSTM Seq2Seq | 30 | 0.0108 | 0.73 |
| Transformer Seq2Seq | 30 | 0.3399 | 0.80 |

Token accuracy measures how many predicted tokens match the correct tokens in the Taylor expansion.

---

## Training Curves
| Model Architecture | Training Curve |
|--------|-------------|
| LSTM Training Loss | ![LSTM Loss](figures/lstm_loss.png) |
| Transformer Training Loss | ![Transformer Loss](figures/transformer_loss.png) |

The Transformer model typically performs better because attention mechanisms allow it to capture relationships between symbolic elements more effectively than LSTM models.

---

## Example Predictions

| | |
|--------|-------------|
| Example input function | cos(3.08*x) |
| True Taylor expansion | 3.749*x**4 − 4.743*x**2 + 1 |
| Predicted expansion | 3.75*x**4 − 4.74*x**2 + 1 |

The model successfully learns the symbolic structure of Taylor expansions.

---

## Repository Structure

FASEROH  
│  
├── Dataset_Generation.ipynb  
├── Preprocessing_Dataset.ipynb  
├── LSTM_and_Transformer.ipynb  
│  
├── taylor_dataset.csv  
├── preprocessed_data.csv  
├── vocab.pkl  
│  
├── figures  
│   ├── lstm_loss.png  
│   ├── transformer_loss.png  
│   └── accuracy_comparison.png  
│  
└── README.md  

---

## Technologies Used

Python  
PyTorch  
SymPy  
NumPy  
Pandas  
Matplotlib  

---

## Conclusion

This project demonstrates that **sequence-to-sequence deep learning models can learn symbolic relationships between mathematical functions and their Taylor expansions**.

The LSTM model provides a strong baseline, while the Transformer architecture improves the modeling of symbolic sequences through attention mechanisms.

Future improvements could include:

- Larger symbolic datasets
- Improved tokenization strategies
- Advanced Transformer architectures
- Symbolic simplification of predictions

---
