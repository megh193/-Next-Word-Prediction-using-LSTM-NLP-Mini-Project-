# 🔤 Next-Word Prediction using LSTM (Deep Learning – NLP)

This project implements a **Next-Word Prediction model** using an **LSTM + Dense neural network** trained on a custom text corpus.  
Given an input phrase, the model predicts the most likely next word repeatedly to generate meaningful and grammatically consistent text.

---

## 📌 Project Objective
To build a language model capable of **predicting the next word** based on previously learned context from text data.

---

## 📂 Dataset
- File used: `IndiaUS.txt`
- Description: Text corpus based on India–US relations containing diplomatic, political, and economic information.
- The dataset is tokenized and converted to padded n-gram sequences for training.

---

## 🧠 Model Architecture
| Layer Type | Purpose |
|------------|---------|
| Embedding | Word vector representation |
| LSTM | Context learning across sequential text |
| Dense (Softmax) | Predict probability of next word |

- Loss: `categorical_crossentropy`
- Optimizer: `adam`

---

## 🚀 Workflow Summary
1. Load and clean dataset
2. Tokenize corpus and create input–output pairs
3. Pad input sequences to fixed length
4. Build and train LSTM model
5. Predict next word iteratively for text generation

---

## 🧪 Example Output
**Input**
Joe biden

**Generated**
Joe biden and indian prime minister narendra modi


---

## ▶️ How to Run the Notebook
1. Install dependencies:
```bash
pip install tensorflow numpy
```

2.Open notebook:
```
jupyter notebook "LSTM implementation.ipynb"
```

3.Run all cells sequentially to:

Preprocess text
Train the model
Generate predictions

