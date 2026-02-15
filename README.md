# AI-Powered Meeting Assistant

## 🚀 Overview
This project is an intelligent **Meeting Assistant** that automates the process of transcribing and summarizing audio recordings. By combining **Automatic Speech Recognition (ASR)** and **Large Language Models (LLMs)**, it transforms raw meeting audio into structured, actionable key points.

## 🎓 Origin
This project was developed as part of the **IBM Generative AI Developer Specialization**. It demonstrates the practical application of foundation models and AI orchestration in a real-world business scenario.

## 🛠️ Technical Stack
- **ASR (Speech-to-Text):** OpenAI Whisper (`whisper-tiny.en`) for efficient and accurate transcription.
- **LLM (Brain):** Meta **Llama 3.2** (11B) hosted on **IBM watsonx.ai**.
- **Orchestration:** **LangChain** for prompt management and LLM chain execution.
- **Interface:** **Gradio** for a user-friendly, web-based audio upload and display.
- **Infrastructure:** Designed for deployment on **IBM Code Engine** (Serverless).

## 📋 Features
- **Batch Audio Transcription:** Slices long audio into 30-second chunks for optimized processing.
- **Factual Summarization:** Uses a low-temperature setting (0.1) to ensure deterministic and accurate meeting summaries.
- **Llama 3 Integration:** Leverages the latest instruction-tuned models for superior context understanding.

## ⚙️ Setup & Usage
1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt