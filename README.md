# 🚗 DRIVE-AWARE

### AI Powered Driver Safety Monitoring System

> "A safe drive saves lives."
> DRIVE-AWARE is built to make every journey smarter and safer.

---

# 🌟 Project Story

Road accidents happen not just because of bad roads —
but because of **human distractions**.

Using AI and computer vision, **DRIVE-AWARE** monitors drivers in real time and detects unsafe behavior such as:

* Using phone while driving 📱
* Looking away from road 👀
* Not focusing on driving ❌
* Unsafe driving posture ⚠️

This system instantly alerts drivers and promotes **responsible driving habits**.

The goal is simple:
**Prevent accidents before they happen.**

---

# 🌐 Live Demo

🔗 **Try here:**
https://drive-safe.streamlit.app/

---

# 🧠 How It Works

DRIVE-AWARE captures live camera feed and uses a trained machine learning model to analyze driver behavior.

### Workflow:

1. Captures live image/video from webcam
2. Processes image using trained ML model
3. Detects driver behavior
4. Classifies safe vs unsafe driving
5. Alerts driver instantly

This happens in real-time with minimal delay.

---

# 🛠️ Tech Stack

### 👨‍💻 Core Technologies

* Python
* Streamlit
* Machine Learning
* Computer Vision

### 🤖 Model

* XGBoost Classifier
* Trained on driver behavior dataset
* Real-time prediction system

### 📦 Libraries Used

* OpenCV
* NumPy
* Pandas
* Scikit-learn
* XGBoost
* Pickle

---

# 📂 Project Structure

```
DRIVE-AWARE/
│
├── app.py                     # Main Streamlit app
├── best_model_XGBoost.pkl     # Trained ML model
├── best_model_xgboost.pkl     # Backup model
├── preprocessing_objects.pkl  # Preprocessing pipeline
├── requirements.txt           # Dependencies
└── README.md                  # Documentation
```

---

# 🚀 Run Locally

### Step 1: Clone repository

```bash
git clone https://github.com/your-username/drive-aware.git
cd drive-aware
```

### Step 2: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 3: Run app

```bash
streamlit run app.py
```

Open browser:

```
http://localhost:8501
```

---

# 🎯 Features

✔️ Real-time driver monitoring
✔️ Detects distraction & phone usage
✔️ Instant safety alerts
✔️ AI-based prediction system
✔️ Lightweight & fast
✔️ Deployed with Streamlit

---

# 🔮 Future Improvements

* 🔊 Voice alert system
* 📊 Driver safety analytics dashboard
* ☁️ Cloud camera integration
* 📱 Mobile app version
* 🚘 Smart car integration

This is just version 1.
The mission is to build a **complete AI driving safety ecosystem**.

---

# 👩‍💻 Developed By

**Sammita Abhay**
AI & Full Stack Developer
Passionate about building real-world AI solutions.

---

# ⭐ Support

If you like this project:

* Star this repository ⭐
* Share with others 🚀
* Give feedback 💡

Together, let's make roads safer using AI.
