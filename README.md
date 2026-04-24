# 🍊 OrangeSum: T5 Text Summarizer

**OrangeSum** is a full-stack Machine Learning application that uses a fine-tuned **T5 (Text-to-Text Transfer Transformer)** model to provide high-quality abstractive summaries of long dialogues. This project demonstrates the complete AI lifecycle: from data preprocessing and model training to deploying a functional web interface.

## ✨ Features
* **Abstractive Summarization:** Generates new, human-like summaries rather than just extracting existing sentences.
* **Fine-Tuned Model:** The T5-small model was specifically trained for 6 epochs on the SamSum dataset to improve conversational understanding.
* **Hardware-Aware:** Automatically detects and utilizes Apple Silicon (MPS), NVIDIA (CUDA), or CPU for optimal performance.
* **Modern Web UI:** A responsive, orange-themed frontend with real-time "Processing..." feedback.
* **Robust Data Cleaning:** Implements regex-based cleaning to strip HTML tags and normalize text for better AI performance.

## 🛠️ Project Structure
```text
.
├── app.py                  # FastAPI Backend & API logic
├── Text_summarizer.ipynb    # Model Training & Research Notebook
├── templates/
│   └── index.html          # Responsive Web Interface
├── requirements.txt        # Python Dependencies
├── .gitignore              # Git Rules (ignores model weights)
└── LICENSE                 # MIT License


## 🚀 Installation & Setup

# Clone the repository
git clone [https://github.com/Sid-240202/fastapi-t5-text-summarizer.git](https://github.com/Sid-240202/fastapi-t5-text-summarizer.git)
cd fastapi-t5-text-summarizer

# Create and activate a virtual environment (Optional but recommended)
python -m venv .venv
# On Windows: .venv\Scripts\activate
# On Mac/Linux: source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt



## Model Preparation

model.save_pretrained("./saved_summary_model")
tokenizer.save_pretrained("./saved_summary_model")
