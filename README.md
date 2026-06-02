# Promenta – AI Habit & Emotion Productivity Assistant

## Overview

**Promenta** is an AI-powered web application designed to improve personal productivity by combining habit tracking, emotion recognition, analytics, and machine learning-based habit insights.

The platform helps users build better routines, monitor emotional well-being, and receive personalized productivity recommendations based on their habits and mood patterns.

---

## Features

### 🔐 User Authentication

* User Registration
* Secure Login & Logout
* Password Hashing using Django Authentication
* Personalized User Dashboard

---

### 📅 Habit Tracker

* Create and manage daily habits
* Mark habits as completed
* Track current and longest streaks
* View habit completion history
* Store habit data in the database

---

### 😊 Emotion Detection (AI)

* Webcam-based emotion recognition
* Powered by MobileNetV2 CNN model
* Detects emotions such as:

  * Happy
  * Sad
  * Angry
  * Neutral
  * Surprise
* Logs emotion history for analysis

---

### 💡 Personalized Suggestions

Based on detected emotions, Promenta provides:

* Productivity recommendations
* Motivational quotes
* Wellness suggestions
* Habit improvement guidance

---

### 📊 Analytics Dashboard

Visual insights including:

* Weekly habit completion trends
* Mood distribution charts
* Streak performance analytics
* Productivity summaries

---

### 🤖 Habit Streak Prediction

Machine Learning model predicts:

* Likelihood of maintaining a habit streak
* Risk of breaking a streak
* Personalized recommendations for improvement

---

## Tech Stack

### Backend

* Python
* Django

### Frontend

* HTML5
* CSS3
* Bootstrap 5
* JavaScript

### Database

* SQLite (Development)
* PostgreSQL (Production)

### AI & Machine Learning

* TensorFlow
* Keras
* MobileNetV2
* Scikit-learn

### Computer Vision

* OpenCV

### Data Visualization

* Matplotlib

---

## Project Structure

```text
Promenta/
│
├── accounts/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   └── forms.py
│
├── habits/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   └── services.py
│
├── emotions/
│   ├── emotion_detection.py
│   ├── models.py
│   └── views.py
│
├── analytics_app/
│   ├── views.py
│   ├── charts.py
│   └── services.py
│
├── ml/
│   ├── streak_predictor.py
│   ├── model.pkl
│   └── training.py
│
├── templates/
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
├── media/
│
├── promenta/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── db.sqlite3
├── manage.py
├── requirements.txt
└── README.md
```

---

## User Workflow

1. User creates an account and logs in.
2. User adds daily habits.
3. User marks habits as completed.
4. User performs emotion analysis using webcam.
5. Promenta records mood data.
6. System generates personalized suggestions.
7. Dashboard displays analytics and progress.
8. Machine learning model predicts future streak performance.

---

## Future Enhancements

* Email reminders
* Goal management system
* AI chatbot assistant
* Calendar integration
* Habit sharing and community features
* Mobile application support
* Cloud deployment

---

## Project Status

🚧 Currently Under Development

Planned Version: v1.0

Core Modules:

* Authentication
* Habit Tracking
* Emotion Detection
* Analytics Dashboard
* ML Streak Prediction

##





