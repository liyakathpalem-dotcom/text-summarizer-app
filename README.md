Text Summarization API using FastAPI and T5

Overview
This project is a text summarization system built using FastAPI and a pretrained T5 model. It takes a dialogue as input and generates a concise summary using natural language processing techniques.

Features
REST API for text summarization
Pretrained T5 model for high quality summaries
Text preprocessing and cleaning
Web interface using HTML templates
Supports CPU, GPU, and Apple MPS acceleration

Tech Stack
Python
FastAPI
Transformers
PyTorch
Jinja2

Project Structure
main.py
requirements.txt
templates
saved_summary_model_T5

Installation
pip install -r requirements.txt

Run the Application
uvicorn main:app --reload

API Endpoint
POST /summarize
Input
{
  "dialogue": "your text here"
}

Output
{
  "summary": "generated summary"
}

Author
Palem Liyakath NavazUddin

