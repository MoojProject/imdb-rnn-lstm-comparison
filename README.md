#  Comparing RNN and LSTM on a Text Dataset**

The goal of this task is to **explore and compare the performance of RNN and LSTM models** on the same text dataset. You will implement both models using Keras, train them on the dataset, and evaluate their performance on the test set.

# RNN vs LSTM on IMDB Dataset

This project compares the performance of **Simple RNN** and **LSTM** models on the **IMDB movie reviews dataset** for sentiment classification (positive vs negative).

The goal is to evaluate how well each model handles sequential text data.

---

## Dataset
- Dataset: IMDB Movie Reviews (Keras)
- Total samples: 50,000 reviews  
- Training: 25,000  
- Testing: 25,000  
- Labels:
  - `0` → Negative
  - `1` → Positive  

---

## Data Preparation
- Vocabulary size limited to: **10,000 words**
- Sequence length: **200 words**
- Padding applied to ensure uniform input size

---

## Models

### Simple RNN
- Embedding layer (32)
- SimpleRNN (64 units)
- Dense output layer (sigmoid)

### LSTM
- Embedding layer (32)
- LSTM (64 units)
- Dense output layer (sigmoid)

---

## 📊 Results

| Model        | Test Accuracy | Test Loss |
|-------------|--------------|----------|
| Simple RNN  | 81.20%       | 0.4296   |
| LSTM        | 86.68%       | 0.3240   |

---

## Results Analysis

### Which model performed better?
The **LSTM model outperformed the Simple RNN**, achieving higher test accuracy.

**Reason:**
  
  This is because LSTM is better at learning long-term dependencies in text sequences

  Reduces vanishing gradient problem

---

### ⏱Training Time
- **Simple RNN** → Faster  
- **LSTM** → Slower 

  The LSTM model  took longer to train because it has a more complex internal structure than  RNN. training speed can improve on GPU 

---

### Sequence Length Effect
- Longer sequences → better context, slower training  
- Shorter sequences → faster, less context  

Sequence length affects both accuracy and training time. Longer sequences may improve performance by keeping more context from the review, but they also increase computation cost and may make training harder.
Shorter sequences train faster, but they may remove useful information.
Choose a length that balances information retention with training cost.

---

## Key Insights
- LSTM is more powerful for text data  
- RNN is simpler but less effective on long sequences  
- Trade-off between accuracy and speed  

---

## Conclusion
LSTM provides better performance in sentiment analysis tasks compared to Simple RNN. However, it comes at the cost of higher computational complexity.

---

## **Resources**

* [Keras Embedding Layer Documentation](https://keras.io/api/layers/core_layers/embedding/)
* [Keras SimpleRNN Documentation](https://keras.io/api/layers/recurrent_layers/simple_rnn/)
* [Keras LSTM Documentation](https://keras.io/api/layers/recurrent_layers/lstm/) -->
---
 