# 🏋️ AI Gym Trainer

An AI-powered virtual fitness coach that provides **real-time exercise detection, posture correction, repetition counting, and voice-based coaching** using Computer Vision, MediaPipe, and Large Language Models (Groq LLM).

---

## 📌 Features

- 🎥 Real-time webcam exercise tracking
- 🤖 AI-powered posture correction
- 🔢 Automatic repetition counting
- 🎙️ Voice feedback using Text-to-Speech
- 🧠 Personalized coaching using Groq LLM
- 📊 Workout statistics and performance tracking
- 💻 Interactive Streamlit dashboard
- ⚡ Lightweight and fast inference using MediaPipe

---

## 🏋️ Supported Exercises

- Push Ups
- Squats
- Lunges
- Shoulder Press
- Biceps Curl

Each exercise includes:

- Rep Counting
- Form Detection
- Stage Detection
- Real-time AI Feedback

---

## 🛠️ Tech Stack

### Programming Language
- Python

### Computer Vision
- OpenCV
- MediaPipe

### AI
- Groq LLM
- Prompt Engineering

### UI
- Streamlit

### Text to Speech
- gTTS

### Data Processing
- NumPy
- Pandas

---

## 📁 Project Structure

```
AI-Gym-Trainer/
│
├── core/
│   ├── base_exercise.py
│   ├── exercise_video_processor.py
│
├── detectors/
│   ├── squat_detector.py
│   ├── pushup_detector.py
│   ├── lunge_detector.py
│   ├── shoulder_press_detector.py
│   └── biceps_curl_detector.py
│
├── services/
│   ├── voice_pipeline.py
│   ├── llm.py
│   ├── tts.py
│   ├── metrics.py
│   └── ...
│
├── ml_models/
│
├── static/
│
├── main.py
├── requirements.txt
├── README.md
└── .gitignore
```

---

# 🚀 Installation

Clone the repository

```bash
git clone https://github.com/yourusername/AI-Gym-Trainer.git
```

Go inside the project

```bash
cd AI-Gym-Trainer
```

Create virtual environment

```bash
python -m venv venv
```

Activate it

### Windows

```bash
venv\Scripts\activate
```

### Linux / Mac

```bash
source venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

# 🔑 Environment Variables

Create a `.env` file in the project root.

```env
GROQ_API_KEY=your_groq_api_key
```

---

# ▶️ Run the Project

```bash
streamlit run main.py
```

The application will open in your browser.

---

# 🧠 How It Works

1. Webcam captures live video.
2. MediaPipe extracts body landmarks.
3. Exercise detector identifies movement.
4. Repetitions are counted.
5. Incorrect posture is detected.
6. Groq LLM generates personalized coaching.
7. Text-to-Speech converts coaching into voice.
8. Feedback is displayed and spoken in real time.

---

# 📊 Future Improvements

- Workout history dashboard
- Calorie estimation
- Exercise recommendation system
- Multi-person detection
- Mobile application
- Cloud deployment
- Progress analytics
- Wearable device integration

---

# 📸 Screenshots

Add screenshots here after uploading them.

Example:

```
screenshots/home.png
screenshots/workout.png
screenshots/feedback.png
```

---

# 📦 Requirements

- Python 3.10+
- Webcam
- Internet connection (for Groq API and gTTS)

---

# 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch

```bash
git checkout -b feature-name
```

3. Commit changes

```bash
git commit -m "Added new feature"
```

4. Push

```bash
git push origin feature-name
```

5. Create a Pull Request

---

# 👨‍💻 Author

**Tanav Mehra**

B.Tech Electronics & Communication Engineering  
Punjab Engineering College (PEC), Chandigarh

---

# ⭐ Support

If you found this project useful, please consider giving it a ⭐ on GitHub.
