# Deep Learning for Depression Detection Wiki

Welcome to the Deep Learning for Depression Detection repository! This page will guide you through the purpose of this project, the deep learning techniques employed, the dataset used, and how to run the repository.

---

## **Table of Contents**
1. [Introduction](#introduction)
2. [Dataset](#dataset)
3. [Models Implemented](#models-implemented)
4. [Results](#results)
5. [Repository File Structure](#repository-file-structure)
6. [Future Improvements](#future-improvements)
7. [Running the Repository](#running-the-repository)

---

## **Introduction**
This repository focuses on exploring various Deep Learning techniques to detect depression from text data. We delve deep into RNNs and their variations, use Transformer models, and establish a baseline with FFNN to compare the performance of complex architectures.

---

## **Dataset**
We've used a dataset comprising text data from various depression-related discussion threads. Each discussion has been meticulously labeled either as "depression" or "non-depression". The data is preprocessed for ease of analysis.

---

## **Models Implemented**
1. **GRU (Gated Recurrent Unit)**: Efficient in capturing long-term dependencies and is computationally more viable than traditional LSTMs.
2. **LSTM (Long Short-Term Memory)**: Known for retaining long-term dependencies in sequential data.
3. **BiLSTM (Bidirectional LSTM)**: An advanced LSTM processing data in both directions, understanding the past and future context.
4. **BERT (Bidirectional Encoder Representations from Transformers)**: A transformer model explicitly crafted for NLP tasks, understanding the complete context of a word.
5. **FFNN (Feed-Forward Neural Network)**: A simple baseline model for performance comparison.
6. **Autoencoder**: Utilized to grasp the semantics of the text data, leading to unsupervised learning using KMeans clustering.

---

## **Results**
The models' prowess was assessed on multiple metrics: precision, recall, F1-score, and accuracy. A brief result is provided below:

| Model  | Precision | Recall | F1-Score | Accuracy |
|--------|-----------|--------|----------|----------|
| GRU    | 0.51      | 0.51   | 0.51     | 0.51     |
| LSTM   | 0.95      | 0.95   | 0.95     | 0.95     |
| BERT   | 0.96      | 0.96   | 0.96     | 0.96     |
| FFNN   | 0.99      | 0.99   | 0.99     | 0.99     |
| BiLSTM | 0.96      | 0.96   | 0.96     | 0.95     |

For detailed graphical and tabular comparisons, see the 'RESULTS.pdf' file.

---

## **Repository File Structure**
- `Baseline.py`: FFNN model's implementation.
- `BERT.py`: Codebase for the BERT model.
- `DATA VISUALISATION.py`: Code for data visualization techniques.
- `DEPRESSION_DETECTION_USING_LSTM_AND_GRU.py`: Houses the code for LSTM and GRU models.
- `RESULTS.pdf`: Detailed model comparison.
- `wordcloud_depression.png`: Visual representation of common words in depression-related discussions.
- `BILSTM.py`: Implementation of the BiLSTM model.
- `AUTOENCODER.py`: Using an LSTM autoencoder for semantic understanding, t-SNE visualizations, and KMeans clustering.

---

## **Future Improvements**
Our next steps involve:
- Enhanced hyperparameter tuning.
- Exploring attention mechanisms.
- Evaluating other cutting-edge models.
- Combining model outcomes for improved accuracy.

---

## **Running the Repository**
1. Clone the repository locally.
2. Ensure Python 3.x and required packages (TensorFlow, Keras, pandas, etc.) are installed.
3. Use a virtual environment for a smooth experience.
4. Navigate to the repo directory and execute the desired Python scripts, e.g., `python DEPRESSION_DETECTION_USING_LSTM_AND_GRU.py`.
5. Open `RESULTS.pdf` for detailed results. For data visualization details, see `DATA VISUALISATION.py`.

> **Note**: Given the resource-intensive nature of deep learning models, it's advised to execute scripts on a GPU-rich machine.

---

Thank you for visiting! We appreciate your interest and contributions to enhance the project further.