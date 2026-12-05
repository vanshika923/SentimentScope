# SentimentScope – Transformer-Based Sentiment Analysis

SentimentScope is a deep learning project that classifies IMDB movie reviews as **positive or negative** using a custom Transformer-based neural network built with PyTorch.

## About the Project

This project was developed as part of the **Udacity AI/ML Nanodegree Scholarship Program**. It provided hands-on experience with deep learning, Natural Language Processing (NLP), Transformer architectures, and model evaluation.

The project explores how Transformer-based models can learn contextual representations of text and use them for binary sentiment classification.

## Dataset

- **Dataset:** IMDB Movie Reviews
- **Training samples:** 22,500
- **Validation samples:** 2,500
- **Testing samples:** 25,000
- **Sentiment classes:** Positive (1) and Negative (0)

## Tech Stack

- **Language:** Python
- **Deep Learning:** PyTorch
- **NLP & Tokenization:** Hugging Face Transformers
- **Tokenizer:** BERT (`bert-base-uncased`)
- **Evaluation:** Scikit-learn
- **Visualization:** Matplotlib, Seaborn

## Model Architecture

The project implements a custom Transformer-based classification model trained from scratch.

Key components include:

- Token Embeddings
- Positional Embeddings
- Transformer Blocks
- Layer Normalization
- Mean Pooling
- Classification Head

**Note:** The BERT tokenizer is used for text tokenization only. The classification model itself is custom-built and does not use pretrained BERT weights.

## Project Workflow

1. Load and explore the IMDB dataset.
2. Preprocess movie reviews using the BERT tokenizer.
3. Create custom PyTorch Dataset and DataLoader classes.
4. Build the Transformer-based classification model.
5. Train the model using Cross-Entropy Loss and AdamW optimizer.
6. Evaluate performance on validation and test datasets.
7. Analyze predictions using classification metrics.

## Results

| Metric | Result |
|---|---:|
| Validation Accuracy | 79.08% |
| Test Accuracy | 77% |

*Results are based on the reported training run. Test accuracy should be confirmed using the final trained model checkpoint.*

## Evaluation Metrics

Model performance is assessed using:

- Accuracy
- Precision
- Recall
- F1-score

## Repository Structure

```text
SentimentScope/
│
├── SentimentScope.ipynb
├── README.md
└── requirements.txt
```

## How to Run

1. Clone the repository:

   ```bash
   git clone <your-repository-url>
   ```

2. Install the required dependencies:

   ```bash
   pip install torch transformers pandas numpy scikit-learn matplotlib seaborn
   ```

3. Download and extract the IMDB dataset.
4. Open `SentimentScope.ipynb` in Jupyter Notebook or Google Colab.
5. Update the dataset path if required.
6. Execute the notebook cells sequentially.

## Learning Outcomes

Through this project, I gained practical experience in:

- Understanding Transformer architecture and self-attention.
- Working with tokenization and NLP preprocessing.
- Building neural network architectures using PyTorch.
- Implementing model training and validation pipelines.
- Evaluating classification models using multiple performance metrics.

---

**Program:** Udacity AI/ML Nanodegree Scholarship Program  
**Project:** SentimentScope – Transformer-Based Sentiment Analysis
