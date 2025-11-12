AG News Classification Using LSTM
📘 Overview

This project, “AG News Classification Using LSTM”, is a deep learning-based text classification system that categorizes news articles into four distinct categories — World, Sports, Business, and Science/Technology.
It combines Natural Language Processing (NLP) techniques with an LSTM (Long Short-Term Memory) neural network to automatically analyze and classify unstructured news text.

A Graphical User Interface (GUI) is also developed to allow real-time predictions for user-entered news headlines.

🧠 Project Objectives

To apply deep learning principles to text classification tasks.

To build and train an LSTM-based NLP model for the AG News dataset.

To preprocess and normalize text data for improved model efficiency.

To evaluate model performance using accuracy and loss metrics.

To develop a GUI interface for real-time category prediction.

To demonstrate model persistence through saving and reloading trained artifacts.

⚙️ System Requirements
🖥️ Software Requirements

Operating System: Windows 10/11, macOS, or Linux

Programming Language: Python 3.8+

IDE/Platform: Jupyter Notebook / Google Colab

Libraries Used:

TensorFlow / Keras – model development

NumPy, Pandas – data manipulation

Matplotlib, Seaborn – visualization

Scikit-learn – evaluation metrics

Tkinter / Streamlit – GUI interface

💾 Hardware Requirements

Processor: Intel i5 / AMD Ryzen 5 or higher

RAM: Minimum 8 GB (16 GB recommended)

Storage: At least 5 GB free space

GPU (optional): NVIDIA GPU with CUDA support for faster training

🧩 Methodology
1️⃣ Data Loading and Inspection

The AG News dataset (from TensorFlow Datasets or Kaggle) contains news titles, short descriptions, and category labels.
The dataset is explored to ensure balance and integrity across all four categories.

2️⃣ Text Normalization

Text preprocessing includes:

Converting text to lowercase

Removing punctuation, numbers, and special characters

Removing stopwords

Trimming extra whitespace

3️⃣ Tokenization

Using Keras Tokenizer, words are converted into integer tokens based on frequency.
This creates a vocabulary index for all unique words in the dataset.

4️⃣ Sequence Creation & Padding

Each tokenized sentence is padded/truncated using pad_sequences() to ensure uniform input length for the LSTM model.

5️⃣ Train-Test Split

The dataset is split into:

80% Training

20% Testing

Labels are encoded into categorical format (one-hot encoding).

6️⃣ Model Architecture
Layer Type	Description
Embedding	Converts words to dense vector representations
LSTM	Captures long-term dependencies in text
Dropout	Prevents overfitting
Dense (ReLU)	Adds non-linearity
Output (Softmax)	Predicts one of the four categories

Compilation Settings:

Optimizer: Adam

Loss Function: Categorical Cross-Entropy

Metric: Accuracy

7️⃣ Model Evaluation

Model performance is evaluated using:

Accuracy

Precision, Recall, F1-score

Confusion Matrix

Training and validation accuracy/loss curves are plotted to track performance.

8️⃣ Model Persistence

Model: Saved in .h5 format

Tokenizer & Label Encoder: Saved as .pkl files using Pickle

These artifacts can be reloaded for prediction without retraining.

🔄 Workflow Summary

Load and explore the AG News dataset

Preprocess and normalize text

Tokenize and pad sequences

Split data into training/testing

Build and compile LSTM model

Train the model

Evaluate accuracy and visualize results

Save model and artifacts

Use GUI for real-time predictions

📊 Results

Test Accuracy: ~59.47%
Test Loss: 1.2281

The model performs moderately well, successfully classifying most news samples.
Confusion occurs mainly between World and Business categories due to overlapping vocabulary.

🖼️ GUI Interface

A user-friendly GUI built using Tkinter allows:

Input of custom news headlines

Real-time category prediction display

🧾 Conclusion

The AG News Classification using LSTM project demonstrates how deep learning can automate text classification.
Despite achieving a moderate accuracy of 59.47%, it successfully establishes the feasibility of using LSTM networks for semantic understanding of news content.
This system provides a base for future enhancements using more advanced NLP models.

🚀 Future Enhancements

Integrate pre-trained embeddings like GloVe or Word2Vec

Upgrade to Bidirectional LSTM or GRU for improved context capture

Experiment with Transformer models like BERT or DistilBERT

Fine-tune hyperparameters for higher accuracy

Expand dataset with more diverse samples

Improve GUI with confidence scores and visual insights
