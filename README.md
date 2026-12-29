# Mini GPT 🧠

A character-level Generative Pre-trained Transformer (GPT) implemented from scratch using Python and PyTorch.

This project explores the fundamental concepts behind Transformer-based language models, including tokenization, embeddings, self-attention, multi-head attention, feed-forward networks and autoregressive text generation.

The model is trained on the Tiny Shakespeare dataset to learn character patterns and generate Shakespeare-style text.

## 🚀 Project Highlights

- Implemented a GPT-style Transformer architecture using PyTorch.
- Built a character-level tokenizer for text encoding and decoding.
- Implemented masked self-attention and multi-head attention.
- Used positional embeddings to capture sequence order.
- Implemented autoregressive text generation.
- Trained the model on the Tiny Shakespeare dataset.
- Evaluated model performance using training and validation loss.

## 🛠️ Tech Stack

| Category | Technology |
|---|---|
| Programming Language | Python |
| Deep Learning Framework | PyTorch |
| Numerical Computing | NumPy |
| Dataset | Tiny Shakespeare |
| Model Architecture | Transformer |
| Tokenization | Character-level |
| Training | Gradient-based optimization |

## 🏗️ Model Architecture

The model follows a decoder-only Transformer architecture.

```text
       INPUT TEXT
            |
     CHARACTER TOKENIZER
            |
      TOKEN EMBEDDINGS
            +
    POSITIONAL EMBEDDINGS
            |
     TRANSFORMER BLOCKS
            |
    MULTI-HEAD ATTENTION
            |
    FEED-FORWARD NETWORK
            |
      LINEAR PROJECTION
            |
       SOFTMAX
            |
   NEXT CHARACTER PREDICTION
            |
     AUTOREGRESSIVE
       TEXT GENERATION
```

## ⚙️ Model Configuration

The following configuration was used for the model:

| Parameter | Value |
|---|---:|
| Embedding Dimension | 64 |
| Number of Attention Heads | 4 |
| Number of Transformer Layers | 4 |
| Batch Size | 16 |
| Block Size | 32 |
| Maximum Training Iterations | 5,000 |
| Model Parameters | Approximately 0.21 Million |
| Dataset | Tiny Shakespeare |

## 🧩 Key Concepts Implemented

### 1. Character-Level Tokenization

Each unique character in the dataset is assigned an integer ID.

This allows the model to convert text into numerical representations that can be processed by neural networks.

### 2. Token Embeddings

Converts character IDs into dense vector representations that the model can learn during training.

### 3. Positional Embeddings

Provides information about the position of each character in a sequence.

### 4. Self-Attention

Allows the model to learn relationships between characters within a context window.

### 5. Multi-Head Attention

Uses multiple attention heads to learn different relationships in the input sequence.

### 6. Feed-Forward Network

Processes the representations produced by the attention mechanism.

### 7. Autoregressive Generation

Predicts one character at a time, using previously generated characters as context.

## 📊 Training and Evaluation

The model was trained using the Tiny Shakespeare dataset.

**Evaluation Results:**

| Metric | Result |
|---|---:|
| Model Parameters | ~0.21M |
| Validation Loss | 1.82 |
| Training Iterations | 5,000 |

Validation loss measures how well the model predicts characters on unseen validation data.

## 💻 Installation and Setup

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd mini-gpt
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install torch numpy
```

### 4. Run the model

```bash
python <YOUR_MAIN_PYTHON_FILE>.py
```

Replace the filename with your actual training script.

## 📚 What I Learned

Through this project, I gained practical understanding of:

- Transformer architecture and decoder-only language models.
- Self-attention and multi-head attention mechanisms.
- Token and positional embeddings.
- Forward propagation and backpropagation.
- Training neural networks using PyTorch.
- Autoregressive language generation.
- Model evaluation using validation loss.

## 🔮 Future Improvements

- Experiment with larger embedding dimensions.
- Increase the number of Transformer layers.
- Experiment with different context window sizes.
- Improve text generation quality.
- Compare different training configurations.
- Explore larger datasets and language models.

## 👨‍💻 Author

1.Training graph
<img width="554" height="455" alt="image" src="https://github.com/user-attachments/assets/5282b27d-95f9-4c35-94af-d6100ef8abd7" />

2. Generated output

<img width="800" height="637" alt="image" src="https://github.com/user-attachments/assets/94394b92-0c0c-42bd-8d9a-532be8451d37" />


**Manoj Madev Naik**

AI & Machine Learning Student | BMS College of Engineering

- GitHub: [manojnaik122](https://github.com/manojnaik122)
- LinkedIn: [Manoj Naik](https://linkedin.com/in/manoj-naik-a81475385)

---

⭐ If you find this project interesting, consider giving it a star!
