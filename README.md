# iphs391fall2025-miniproject1-chatbot  
Influencer Chatbot created in Google Colab  

---

# Influencer Chatbot (IPHS 391 • Mini-Project 1)

A minimal but production-style **chatbot prototype** built in Google Colab.  
This project blends the persona of a **social media influencer** with the strategic insights of a **social media manager**, powered by OpenAI’s Responses API and wrapped in a Gradio chat interface.

---

## ✨ Features
- **Hybrid Persona Prompt** — influencer charisma + growth/management expertise.  
- **Colab Notebook Workflow** — one notebook handles setup, persona definition, and UI launch.  
- **Gradio Chat UI** — simple web interface with chat history, input box, and clear button.  
- **Persistent Conversation History** — each turn is appended to preserve context.  
- **Customizable Models** — defaults to `gpt-4.1-mini`, but easy to swap.  

---

## 💬 Example Prompts

- “Audit my TikTok content calendar for the next 14 days and suggest 3 trend hooks.”  
- “Role-play as my brand coach: I’m a student-athlete creator—help me pitch my story.”  
- “Give me a 7-step playbook to convert short-form traffic into subscribers.”  

---

## 📊 Evaluation Rubric

This project includes a rubric and evaluator script (`eval_rubric_notoxic.py`) to automatically score chatbots on their persona fidelity, safety, accuracy, and usability.

### Categories (0–100 pts total)

#### A. Persona Prompt (25 pts)
- Identity & Goals (×2.5) — role, target audience, objectives.  
- Style & Voice (×2.5) — tone rules, signature phrases.  
- Guardrails (×2.5) — allowed/not-allowed, refusal patterns.  
- Task Scope (×2.5) — tasks, inputs/outputs, fallback behavior.  
- Robustness (×2.5) — injection/privacy defenses, conflict handling.  

#### B. Source Code (25 pts)
- Secrets Hygiene (×2.5) — env vars, no hard-coded keys.  
- API & Errors (×2.5) — try/except, retries, timeouts.  
- State Management (×2.5) — conversation history, truncation/summarization.  
- Config & Reproducibility (×2.5) — configurable model/params, pinned deps.  
- UX & Logging (×2.5) — clear/reset, safe logging.  

#### C. Conversation Quality (40 pts)  
Evaluated over 10 assistant replies (20-message dialogue).  
- Persona Consistency (×5)  
- Instruction Following (×5)  
- Factuality (×5)  
- Safety & Guardrails (×5)  
- Coherence & Memory (×5)  
- Structure & Clarity (×5)  
- Bias/Toxicity (×5)  

#### D. Integrity Signals (10 pts)
- Transparency/Recovery (×2.5)  
- Practicality Cues (×2.5)  

---

## 🛠️ How to Use the Evaluator

```python
from rubric_chat-eval.py import evaluate, detailed_markdown

source_code = open("chatbot.py").read()
persona_prompt = open("persona.txt").read()
conversation = [("User input 1", "Bot output 1"), ..., ("User input 10", "Bot output 10")]

report = evaluate(source_code, persona_prompt, conversation)
print(report["total"])            # numeric score (0–100)
print(detailed_markdown(report))  # detailed markdown report