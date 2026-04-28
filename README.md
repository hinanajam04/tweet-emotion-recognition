# 🎭 Tweet Emotion Recognition with TensorFlow

> A deep learning project that classifies the emotion behind a tweet into one of **6 categories** using a Bidirectional LSTM model.

---

## 📌 Demo

```
Tweet     : "i feel so happy today everything is going great"
Predicted : Joy  ✅  (98.3% confidence)
```

---

## 📊 Emotions Detected

| Label | Emotion  |
|-------|----------|
| 0     | Sadness  |
| 1     | Joy      |
| 2     | Love     |
| 3     | Anger    |
| 4     | Fear     |
| 5     | Surprise |

---

## 🏗️ Model Architecture

```
Input (tweet text)
      ↓
Embedding Layer    (vocab=10,000 · dim=16 · seq_len=30)
      ↓
Bidirectional LSTM (20 units, return_sequences=True)
      ↓
Bidirectional LSTM (20 units)
      ↓
Dense              (6 units, softmax)
      ↓
Predicted Emotion
```

---

## 📁 Project Structure

```
tweet_emotion_recognition/
│
├── tweet_emotion_recognition.ipynb   ← Main notebook (fully commented)
├── README.md                         ← This file
└── requirements.txt                  ← Python dependencies
```

---

## 🚀 Quick Start

### 1. Clone the repo
```bash
git clone https://github.com/YOUR_USERNAME/tweet-emotion-recognition.git
cd tweet-emotion-recognition
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the notebook
```bash
jupyter notebook tweet_emotion_recognition.ipynb
```
Or open directly in **Google Colab** (GPU recommended).

---

## 📦 Requirements

```
tensorflow>=2.0
datasets
scikit-learn
matplotlib
numpy
```

---

## 📈 Results

| Metric         | Score  |
|----------------|--------|
| Test Accuracy  | ~87%   |
| Best Val Acc   | ~88%   |
| Epochs Trained | ~7–9   |

### Confusion Matrix
The model performs best on **Joy** and **Sadness** (dominant classes).  
**Love** and **Surprise** are occasionally confused due to fewer training samples.

---

## 🗂️ Dataset

- **Name:** [dair-ai/emotion](https://huggingface.co/datasets/dair-ai/emotion)
- **Source:** Hugging Face Datasets
- **Size:** 20,000 tweets (16k train / 2k val / 2k test)

---

## 💡 Future Improvements

- [ ] Use pre-trained embeddings (GloVe / FastText)
- [ ] Fine-tune a transformer model (BERT / DistilBERT)
- [ ] Add a Dropout layer to reduce overfitting
- [ ] Deploy as a REST API with FastAPI

---

## 👤 Author

**Hina Najam**  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-blue?logo=linkedin)](https://www.linkedin.com/in/hina-najam-2b8a70339/)  
[![GitHub](https://img.shields.io/badge/GitHub-black?logo=github)](https://github.com/hinanajam04)

---

## 📄 License

This project is licensed under the MIT License.
