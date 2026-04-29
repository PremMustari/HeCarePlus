# HerCare+: Advanced AI Health Platform for PCOS Management

HerCare+ is a modular, microservice-based platform designed to empower women in managing Polycystic Ovary Syndrome (PCOS) through state-of-the-art AI diagnostics, secure data vaulting, and personalized wellness guidance.

## 🏗️ Architecture

The system is built as a distributed network of 6 specialized microservices, coordinated by a central master ignition system.

1.  **Gateway (Node.js/Express)**: The central hub for authentication (Local & Google OAuth), secure file vaulting, and dashboard orchestration.
2.  **Ultrasound API (Flask/TensorFlow)**: Performs automated detection of polycystic patterns using a customized **MobileNetV2** architecture.
3.  **Lab Scanner (Flask/PaddleOCR)**: Extracts and interprets medical lab results from uploaded reports.
4.  **Exercise Engine (Flask)**: Serves a curated database of **800+ exercises** with multi-frame image sequences for guided workouts.
5.  **Yoga AI (Flask)**: Provides specialized yoga guidance with pose estimation for PCOS-specific routines.
6.  **Noreport API (Flask/Scikit-Learn)**: Utilizes a **Random Forest** model for rapid PCOS risk assessment based on symptom inputs.

## 🌟 Key Features

### 🔐 Secure Vault & Privacy
- **End-to-End Encryption**: User data and medical files are protected using **AES-256-GCM**.
- **Google Drive Integration**: Seamlessly backup and sync your medical vault to a private "Vault" folder in your Google Drive.
- **Privacy First**: Secure session management and encrypted user profile fields.

### 🧠 Diagnostic Intelligence
- **AI Ultrasound Analysis**: Instant diagnostic insights from ultrasound images with confidence scoring.
- **Automated Lab Interpretation**: Converts complex medical reports into easy-to-understand summaries.
- **Symptom-Based Assessment**: Multi-factor risk analysis using advanced machine learning.

### 🥗 Personalized Wellness
- **AI Meal Planner**: Generates PCOS-friendly recipes based on available ingredients using **Groq (Llama 3)**.
- **Adaptive Workout Library**: Searchable database of 800+ exercises tailored for hormonal health.
- **Smart Yoga Companion**: Real-time pose guidance and routines designed for PCOS management.

## 🚀 Quick Start

### Prerequisites
- **Node.js** v20+
- **Python** 3.11+
- **Docker Desktop** (Optional, for containerized deployment)

### ⚡ Master Ignition (Recommended)
Launch the entire ecosystem with a single command using the built-in controller:
```bash
python app.py
```
*This script automatically clears zombie processes, initializes all 6 services, and starts a health-check watchdog.*

### 🐳 Containerized Deployment
Deploy the full production-ready stack using Docker Compose:
```bash
docker-compose up --build
```

## ⚙️ Configuration

1.  Copy `.env.example` to `.env`.
2.  Configure your API keys:
    - `GROQ_API_KEY`: For AI Chat and Meal Planning.
    - `GOOGLE_CLIENT_ID / SECRET`: For OAuth and Drive integration.
    - `MASTER_KEY`: 32-byte hex string for AES encryption.
    - `SMTP_USER / PASS`: For "Forgot Password" email functionality.

## 📊 Monitoring & Telemetry

Experiment tracking and AI performance metrics are handled by **MLflow**.
- **Dashboard**: Access the tracking UI at `http://localhost:5005`.
- **Metrics**: Monitor model confidence, response times, and prediction artifacts.

## 📄 License
This project is for academic and research purposes.
