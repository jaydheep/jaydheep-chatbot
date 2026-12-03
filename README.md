# JK Bot

A chatbot that only answers questions about **Jaydheep R**. Built with **FastAPI** and **Google Gemini**.

- Ask about his skills, experience, projects or how to contact him.
- Ask for anything else and it politely refuses.
- Ask about getting your own chatbot (or any AI app) built and it gives his contact details.

## How it stays on topic
1. The system prompt only allows the facts in `PROFILE` inside `api/chat.py`.
2. Gemini must reply as JSON: `{"on_topic": bool, "answer": str}`.
3. If `on_topic` is false, the server throws away the model's text and sends a fixed refusal.

## Deploy on Vercel
1. Import this repo in Vercel. Name the project `jaydheep-chatbot`.
2. Add an environment variable `GEMINI_API_KEY` (free key: https://aistudio.google.com/apikey).
3. Deploy.

Optional: `GEMINI_MODEL` (comma separated model ids, tried in order). Default: `gemini-3.5-flash,gemini-3.1-flash-lite`.

## Run locally
```
pip install -r requirements.txt uvicorn
set GEMINI_API_KEY=your-key        # Windows (use export on Mac/Linux)
uvicorn api.chat:app --reload
```
Open `public/index.html` in the browser after pointing its fetch URL to `http://localhost:8000/api/chat`.

Created by jaydheep R (JK)
