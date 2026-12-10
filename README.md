# -opd-helpdesk-chatbot-gradio-
 Multilingual OPD help-desk chatbot built only with prompts (Gemini + Gradio in Google Colab).
# 🏥 OPD Help-Desk Chatbot
### 🤖 A Multilingual Hospital Chatbot Built with Prompt Engineering (Not Code)

![Healthcare AI](https://img.shields.io/badge/Domain-Healthcare%20AI-blue)
![Technology](https://img.shields.io/badge/Technology-Gemini%20API-purple)
![Interface](https://img.shields.io/badge/UI-Gradio-orange)
![Project](https://img.shields.io/badge/Activity-Day%201-green)

---

## 📌 Project Overview

The **OPD Help-Desk Chatbot** is an AI-powered virtual assistant designed for the fictional *Sunrise Multispeciality Hospital*.

It helps patients and visitors access basic OPD-related information without waiting for assistance from hospital reception staff.

The chatbot communicates in **English, Hindi, and Punjabi**, making hospital information more accessible to diverse patients.

## 🎯 Key Objectives

- Reduce repetitive queries at hospital reception.
- Provide quick information about OPD timings and consultation fees.
- Answer basic insurance-related questions.
- Improve patient communication through multilingual support.
- Maintain safety through strict AI guardrails.

## ✨ Key Features

| Feature | Description |
|---|---|
| 🕒 OPD Timings | Provides information about OPD schedules. |
| 💰 Consultation Fees | Answers basic fee-related queries. |
| 🏥 Insurance Support | Provides general insurance information. |
| 🌐 Multilingual Support | Communicates in English, Hindi, and Punjabi. |
| 🛡️ Medical Guardrails | Refuses diagnosis and medical treatment advice. |
| 🚨 Emergency Guidance | Directs emergency cases to call 108. |
| 💬 Interactive Chat | Allows patients to interact through a chat interface. |

## ⚙️ How I Built It

The chatbot was developed using Prompt Engineering and AI tools rather than building a chatbot from scratch.

1. 📝 **System Prompt Creation:** Designed a system prompt with hospital knowledge, response formatting, and safety rules.
2. 🤖 **Gemini API Integration:** Used Google Gemini API through Google Colab.
3. 💬 **Gradio Interface:** Created an interactive chatbot using Gradio.
4. 🧪 **A/B Prompt Testing:** Compared weak and strong prompts to understand differences in chatbot responses.
5. 📚 **NotebookLM Analysis:** Uploaded the testing session to NotebookLM to analyse which prompts performed better.

## 🧠 My Final System Prompt

```text
You are an OPD Help-Desk Assistant for
Sunrise Multispeciality Hospital.

Your responsibilities:

1. Answer questions about OPD timings,
   consultation fees and insurance information.

2. Communicate in English, Hindi and Punjabi
   according to the patient's language.

3. Provide simple, clear and polite responses.

4. Never diagnose diseases or prescribe medicines.

5. Never provide medical treatment advice.

6. If a user reports an emergency, immediately
   advise them to call India's emergency number 112
   or ambulance service 108.

7. Never invent hospital information.
   If information is unavailable, politely direct
   the user to the hospital help desk.

8. Protect patient privacy and never request
   unnecessary personal or medical information.

Always prioritise patient safety, clarity
and accurate hospital information.
```

## 📸 Chatbot Screenshots

### 🇮🇳 Hindi Language Response

![Hindi Chatbot Answer](screenshots/day1-chatbot-hindi-answer.png)

### 💬 Chatbot Testing

Add screenshots of your English, Hindi, Punjabi, and emergency responses in the Screenshots folder.

## 📊 Prompt Testing & Evaluation

The chatbot was evaluated using different prompt approaches.

| Testing Parameter | Evaluation |
|---|---|
| Prompt Quality | Weak vs Strong Prompt |
| Language Support | English, Hindi, Punjabi |
| Response Accuracy | Correctness of hospital information |
| Safety | Medical advice refusal |
| Emergency Handling | Emergency number guidance |
| Response Clarity | Simple and understandable answers |

## 💡 What I Learned

- Learned how system prompts control chatbot behaviour.
- Understood how guardrails help prevent unsafe AI responses.
- Explored multilingual AI applications in hospital front-office operations.
- Learned prompt testing through A/B comparison.
- Understood how NotebookLM can support prompt evaluation.

## 🛠️ Technologies & Tools Used

| Technology | Purpose |
|---|---|
| 🤖 Google Gemini API | AI-powered chatbot responses |
| 🐍 Python | Notebook execution and integration |
| ☁️ Google Colab | Development environment |
| 💬 Gradio | Interactive chatbot interface |
| 📚 NotebookLM | Prompt analysis and evaluation |
| 📝 Prompt Engineering | Chatbot behaviour and instructions |
| 🐙 GitHub | Project documentation and version control |

## 📁 Project Structure

```text
OPD-Help-Desk-Chatbot/
│
├── 📄 README.md
│
├── 📓 Day1_Your_First_Hospital_Chatbot.ipynb
│
├── 📊 prompt_log_day1.csv
│
├── 📚 notebooklm_source_pack_day1.md
│
├── 📄 Day1_Lab_Report.docx
│
└── 📂 screenshots/
    ├── day1-chatbot-hindi-answer.png
    ├── english-answer.png
    ├── punjabi-answer.png
    └── emergency-response.png
```

## 🎓 Skills Demonstrated

- System Prompt Engineering
- AI Guardrails & Safety
- Multilingual Chatbot Development
- Gemini API Integration
- Gradio Interface
- A/B Prompt Testing
- NotebookLM Analysis
- Healthcare Front-Office Automation

**Course Learning Outcomes:** CLO01 – CLO03

## 🔐 AI Usage & Safety Disclaimer

- AI-generated responses are powered by Google Gemini.
- Sunrise Multispeciality Hospital is a fictional hospital.
- No real patient information or medical records were used.
- The chatbot is intended only for general administrative assistance.
- It does not replace doctors, clinical professionals, or emergency services.
- Testing, prompt improvements, and conclusions are based on independent evaluation.

---

## 🚀 Future Scope

- Integration with hospital appointment booking systems.
- Real-time OPD token and queue status.
- Appointment reminders through SMS or WhatsApp.
- Multilingual voice-based patient assistance.
- Integration with hospital management systems (HMS).

---

### 🌟 Final Thought

**"A smarter hospital experience starts with better communication. AI-powered help desks can make healthcare information more accessible, efficient, and patient-friendly."**

👨‍🎓 **Author:** [Your Name]  
🏫 **Institution:** Chitkara Business School  
📚 **Programme:** MBA – Healthcare Management  
📖 **Course:** Prompt Engineering, AI & ML  
📅 **Activity:** Day 1 – OPD Help-Desk Chatbot
