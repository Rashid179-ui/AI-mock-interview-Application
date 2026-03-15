AI Mock Interview Application

An AI-powered mock interview platform that simulates real technical interviews using LLMs (Large Language Models).

The system analyzes a candidate’s resume and dynamically generates interview questions. It also evaluates answers and provides feedback to help users improve their interview performance.

✨ Features
🤖 AI Question Generation

Resume-based interview questions

Powered by TinyLlama LLM + LoRA fine-tuning

🧠 Answer Evaluation

Uses sentence embeddings to compare candidate answers with reference answers

Generates similarity scores and evaluation metrics

📄 Resume Analysis

Extracts skills and keywords from candidate resumes

Generates tailored interview questions

💻 Full Stack System

Frontend: React / TypeScript

Backend: Node.js (Express)

AI Service: Python FastAPI microservice

LLM: TinyLlama with LoRA adapters

🏗️ System Architecture

Frontend (React)
⬇
Node.js Backend (Express)
⬇
Python FastAPI Service
⬇
TinyLlama LLM (LoRA fine-tuned)

🛠️ Tech Stack
Layer	Technology
Frontend	React, TypeScript
Backend	Node.js, Express
AI Service	Python, FastAPI
LLM	TinyLlama
Fine-tuning	LoRA
Embeddings	Sentence Transformers
ML Framework	PyTorch
📂 Project Structure
AI-mock-interview
│
├── my_app
│   ├── frontend
│   ├── backend
│   └── llm_service
│       ├── model_service.py
│       └── requirements.txt
│
├── screenshots
└── README.md
⚙️ Running the Project
1️⃣ Clone the repository
git clone https://github.com/Rashid179-ui/AI-mock-interview-Application.git
2️⃣ Install dependencies

Backend:

npm install

AI Service:

pip install -r requirements.txt
3️⃣ Start the services

Run FastAPI service:

python model_service.py

Run backend server:

npm start
Example API Endpoints

Generate interview questions:

POST /generate_questions

Evaluate answer:

POST /evaluate_answer
👨‍💻 Author

Rashid Bashir

AI/ML Developer | Java Developer

🎯 Future Improvements

Voice-based AI interview

Real-time coding interviews

Detailed AI feedback

Performance analytics dashboard
