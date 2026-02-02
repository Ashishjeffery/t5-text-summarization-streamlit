# T5 Text Summarization using Streamlit

## 📌 Project Overview
This project implements an **abstractive text summarization system**
using a fine-tuned **T5 (Text-to-Text Transfer Transformer)** model.
The model is deployed using **Streamlit**, allowing users to input
raw text and generate concise summaries interactively.

## 🧠 Key Concepts
- Natural Language Processing (NLP)
- Abstractive Text Summarization
- Transformer-based Models
- T5 (Text-to-Text Transfer Transformer)
- Model Inference
- Streamlit Web Deployment

## 🛠️ Tech Stack
- Python
- Hugging Face Transformers
- T5 (Pre-trained Language Model)
- Streamlit
- PyTorch

## 🏗️ Model Details
- Base model: T5
- Task formulation: `summarize: <input_text>`
- Input text is tokenized and truncated to a maximum length
- Summary generated using beam search decoding

## 📊 Dataset
- News articles dataset used for training and evaluation
- Dataset file: `news_summary.csv`
- Dataset not included for deployment efficiency

## 🖥️ Application Workflow
1. User enters article text in the Streamlit UI
2. Text is tokenized using T5 tokenizer
3. Fine-tuned T5 model generates an abstractive summary
4. Summary is displayed on the web interface

## ▶️ How to Run the Application
1. Install dependencies:
2. streamlit run streamlit_app.py

