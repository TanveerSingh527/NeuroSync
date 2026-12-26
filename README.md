# 🧠 NeuroSync: Real-time Focus & Stress Management

<div align="center">
  <img src="data/storyboard_neurosync.png" alt="NeuroSync Dashboard Main View" width="100%">
  <br>
  <br>
  <p>
    <b>A real-time neurofeedback platform leveraging the Muse 2 EEG headband to optimize student focus and instructor insights.</b>
  </p>
  <p>
    <img src="https://img.shields.io/badge/Frontend-React_%2B_Vite-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React + Vite" />
    <img src="https://img.shields.io/badge/Backend-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
    <img src="https://img.shields.io/badge/ML-scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white" alt="scikit-learn" />
    <img src="https://img.shields.io/badge/Hardware-Muse_2-blue?style=flat-square" alt="Muse 2" />
  </p>
</div>

---

## 📖 Overview

**NeuroSync** bridges the gap between biological signals and digital learning environments. By processing raw brainwave and PPG data from a Muse 2 headband, it uses machine learning to classify mental states (**Focus**, **Stress**, **Calmness**) in real time—providing immediate feedback loops to help students stay in the zone while giving instructors anonymized insights into classroom engagement.

## 📸 Interface & Features

### 1. The Student Dashboard
<img src="data/student_dashboard.png" alt="Student Dashboard" width="100%">

**For Improving Personal Focus:**
* **🎧 Adaptive Audio Feedback:** Intelligently layers binaural beats over ambient sounds when focus scores drop below baseline.
* **💡 Proactive Coaching:** Detects high stress and suggests 1-minute breathing exercises.
* **🧘 Focus Trainer:** Gamified mode to practice keeping real-time focus scores above a target threshold.
* **📊 Personal Analytics:** Detailed breakdown of peak focus times and effective study durations.

### 2. The Instructor Dashboard
<img src="data/instructor_dashboard.png" alt="Instructor Dashboard" width="100%">

**For Understanding Classroom Engagement:**
* **🌡️ Class Focus Meter:** Anonymized, aggregated real-time view of the entire room's mental state.
* **😟 Stress Detection:** Identifies specific lecture moments that caused widespread confusion or anxiety.
* **📈 Longitudinal Analysis:** Tracks engagement trends over the semester to identify challenging course material.

---

## 🚀 System Architecture

The core data flow of NeuroSync operates in a low-latency loop:

1. **Data Acquisition:** Streams 4-channel EEG and PPG data from the Muse 2 headband over Bluetooth (BLE) using Lab Streaming Layer (`muselsl`).
2. **Backend Processing:** FastAPI server ingests high-frequency streams, filters noise with SciPy, and extracts frequency-band and heart-rate features (Alpha/Beta/Theta + HeartPy).
3. **ML Classification:** A trained `scikit-learn` Random Forest model classifies the user's mental state in real time.
4. **Frontend Feedback:** The React + Vite dashboard polls/receives processed metrics and renders live charts and coaching prompts.

## 🛠️ Tech Stack

| Component | Technology | Description |
| :--- | :--- | :--- |
| **Hardware** | **Muse 2** | 4-channel EEG + PPG headband via BLE / Lab Streaming Layer |
| **Frontend** | **React + Vite + Radix UI + Recharts** | Interactive student and instructor dashboards (`wellbeing-ui/`) |
| **Backend** | **FastAPI + Uvicorn** | Signal processing and ML inference API (`mock-backend/`) |
| **ML & Signal Processing** | **scikit-learn, SciPy, HeartPy, Muse LSL** | Filtering, feature extraction, and Random Forest mental-state classification |

## 💻 Local Development Setup

To run NeuroSync with live hardware, you will need a **Muse 2 Headband** and a Bluetooth-enabled machine.

### Prerequisites
* Node.js v18+
* Python 3.10+
* Muse LSL (`muselsl`)

### Installation & Running

1. **Clone the repository**
   ```bash
   git clone https://github.com/iam-tanveer/NeuroSync.git
   cd NeuroSync
   ```

2. **Start the Backend (Terminal 1)**
   ```bash
   cd mock-backend
   python -m venv .venv
   # Windows: .venv\Scripts\activate  |  macOS/Linux: source .venv/bin/activate
   pip install -r requirements.txt
   python api_connected.py
   ```

3. **Start the Frontend (Terminal 2)**
   ```bash
   cd wellbeing-ui
   npm install
   npm run dev
   ```

4. **Connect the Muse 2 Headband (Terminal 3)**
   Ensure your Muse 2 is in pairing mode and start the LSL stream:
   ```bash
   muselsl stream
   ```

---

<div align="center">
  <p><i>Built with 🧠 at NatHacks</i></p>
</div>
