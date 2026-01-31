🏥 Omni Health AI – Intelligent Healthcare Diagnosis System
📌 Project Overview

Omni Health AI is an end-to-end AI-powered healthcare backend system that simulates how modern hospitals use Artificial Intelligence for medical image analysis, voice-based symptom detection, and automated medical report generation.

The system integrates Computer Vision, Speech-to-Text, and Deep Learning into a single unified platform using FastAPI.

This project is designed as a practical academic + industry-ready AI application.

🎯 Problem Statement

Traditional medical diagnosis requires:

Manual analysis of X-ray images

Verbal explanation of symptoms

Manual preparation of reports

This process is:

Time-consuming

Error-prone

Not scalable

Omni Health AI aims to automate and assist this workflow using AI.

🚀 Key Features
🩻 X-ray Image Analysis

Accepts chest X-ray images

Validates whether the uploaded image looks like a real X-ray

Uses a CNN (ResNet-based) deep learning model for diagnosis

Predicts:

Pneumonia

Normal condition

🎙️ Voice-Based Symptom Analysis

Accepts patient voice input

Converts speech to text using OpenAI Whisper

Extracts patient-reported symptoms automatically

📄 Automated Medical Report Generation

Combines:

X-ray diagnosis

Voice-based symptoms

Generates:

Structured JSON medical report

Downloadable PDF medical report

Designed in a doctor-style clinical format

🌐 Web API + Frontend

Built using FastAPI

Interactive API testing via Swagger UI (/docs)

Simple HTML frontend for uploads and testing

Fully deployable on cloud (Render)

🧠 Technologies Used
Backend

FastAPI – API framework

Uvicorn – ASGI server

AI / ML

PyTorch – Deep Learning framework

TorchVision – CNN models

ResNet (Transfer Learning) – X-ray classification

OpenCV – Image preprocessing

NumPy – Numerical operations

Speech Processing

OpenAI Whisper – Speech-to-text

FFmpeg – Audio processing

Report Generation

ReportLab – PDF medical reports

Deployment

GitHub – Version control

Render Cloud – Online deployment

🏗️ System Architecture
X-ray Image ──▶ Image Validation ──▶ CNN Diagnosis
                                      │
Voice Input ──▶ Speech-to-Text ────────┤
                                      │
                        Medical Report Generator
                               │
                         JSON + PDF Output