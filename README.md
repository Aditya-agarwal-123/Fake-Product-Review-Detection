# IdentifyFakeReviews
Fake Product Review Detection (BERT + Flask API)

This project is a complete end-to-end system for detecting fake vs. real product reviews using a fine-tuned BERT model.
It includes:

A trained NLP model (nlp_model.pth)

Flask backend API for inference

Simple frontend (index.html) for user interaction

Full training notebook and dataset

🚀 Project Overview

Fake reviews impact buying decisions and distort product ratings.
This project uses Transformers (BERT) and PyTorch to classify any review into:

Positive / Real Review

Negative / Fake Review

The system consists of:

Backend API (app.py)

Frontend UI (index.html)

Trained Model (nlp_model.pth)

Training Notebook (FakeReviewModel.ipynb)

📁 Repository Structure
/Fake-Review-Detection/
│
├── app.py
├── index.html
├── FakeReviewModel.ipynb
├── reviews_dataset.csv
│
├── model/
│   ├── nlp_model.pth
│   └── README.md          (optional short description)
│
└── requirements.txt

⚙️ Installation & Setup
1. Create and activate a virtual environment (optional but recommended)
python -m venv env
source env/bin/activate     # macOS/Linux
env\Scripts\activate        # Windows

2. Install dependencies
pip install -r requirements.txt

▶️ Running the Project
Step 1 — Start the Flask backend
python app.py


The server will start at:

http://127.0.0.1:5000/

Step 2 — Open the frontend

Open index.html in any browser
(or access via the Flask route if configured).

Step 3 — Predict

Enter any product review → click Predict → result is shown as:

Real Review (Positive)

Fake Review (Negative)

🔌 API Usage
Endpoint: /predict

Method: POST
URL: http://127.0.0.1:5000/predict

Request JSON
{
  "text": "This is an example review."
}

Response
{
  "prediction": "Positive"
}


or

{
  "prediction": "Negative"
}

🧠 How It Works

The backend loads the pretrained BERT model from model/nlp_model.pth

Input text is tokenized using HuggingFace Transformers

Model predicts whether the review resembles:

Authentic user feedback

Generated or manipulated content

The model was trained on a labeled dataset of real and fake reviews.

🛠️ Tech Stack
Backend

Python

Flask

Flask-CORS

Machine Learning

PyTorch

Transformers (BERT)

Pandas

Scikit-Learn

Frontend

HTML + JavaScript (Fetch API)

🧪 Training Notebook

FakeReviewModel.ipynb contains:

Data preprocessing

Tokenization

Model training

Evaluation

Saving the final model

This notebook can be used to retrain or fine-tune the model on a new dataset.

🔽 Download the Trained Model

The trained BERT model is not included in this repository due to size limits.

Download it here:
👉 https://drive.google.com/file/d/1EnqPzWdP-SHnyR_VmO-YcOUhdXitBaJ6/view?usp=sharing

After downloading, place the file inside:

model/nlp_model.pth


🧩 Common Issues
Model Not Loading

Ensure nlp_model.pth is present inside the model/ directory.

Folder structure must match exactly.

CORS Errors

Already handled using flask-cors.

Blank Response on Frontend

Ensure Flask server is running before opening index.html.

⭐ Future Improvements

Add dashboard UI with confidence scores

Deploy using Docker or Render

Extend dataset for multi-category detection

Add training scripts for automated retraining