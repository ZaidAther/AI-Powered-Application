# 💪 ActiveTrack: AI-Powered Fitness App

> A cross-platform mobile fitness app (React Native + Expo) with a Flask backend that uses unsupervised machine learning to build personalized meal and workout plans.

![React Native](https://img.shields.io/badge/React%20Native-Expo-000020)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6)
![Flask](https://img.shields.io/badge/backend-Flask-000000)
![scikit-learn](https://img.shields.io/badge/ML-scikit--learn-F7931E)
![MySQL](https://img.shields.io/badge/db-MySQL-4479A1)

## ✨ Features

- **Onboarding flow.** Gender, age, height, weight, goal, training level, activity level, target muscle groups and workout intensity.
- **Personalized meal plans.** Foods from a nutrition dataset are grouped with **K-Means** (5 clusters on standardized nutrient values). Each meal plan is drawn from the cluster that matches the user's profile, with portions adjusted per serving.
- **Personalized workout plans.** Exercises are grouped with **agglomerative (hierarchical) clustering** and filtered by target muscle groups. The program length and days per week depend on the user's goal, intensity and activity level.
- **Accounts.** Sign up and log in with hashed passwords (Werkzeug), plus email password reset using time-limited signed tokens (itsdangerous + Flask-Mail).
- **Mobile UI.** Home, workouts, exercise details, nutrition, food details and profile screens, with bottom-tab and stack navigation (React Navigation, UI Kitten, React Native Paper).

## 🧱 Architecture

```mermaid
flowchart LR
    A[📱 Expo app<br/>React Native + TS] -- REST/JSON --> B[Flask API]
    B --> C[(MySQL<br/>users · user_data · meal_plans)]
    B --> D[ML engine<br/>K-Means · Agglomerative]
    D --> E[nutrition.csv<br/>GymExercisee.csv]
```

| Endpoint | Purpose |
|---|---|
| `POST /signup`, `POST /login`, `GET /logout` | Authentication |
| `POST /password_reset_request`, `/reset_password/<token>` | Email password reset |
| `POST /save_user_data` | Store the onboarding profile |
| `POST /recommend_meal_plan` | Clustered meal plan |
| `POST /recommend_workout_plan` | Clustered multi-week workout plan |

## 🚀 Getting started

### Backend (Flask)

```bash
pip install -r requirements-backend.txt
cp .env.example .env        # fill in the values, then export them
python backend.py           # serves on http://0.0.0.0:5000
```

Settings are read from environment variables:

| Variable | Purpose |
|---|---|
| `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` | MySQL connection (database `Fitness_db` by default) |
| `MAIL_USERNAME`, `MAIL_PASSWORD` | Gmail address and **app password** for reset emails |

### Mobile app (Expo)

```bash
npm install
npx expo start              # press a for Android, i for iOS, or scan the QR code with Expo Go
```

> The screens call the backend at a local network IP (for example in `screens/HomeActive.tsx`). Change it to your machine's IP so your phone can reach the Flask server.

## 📁 Project structure

```
├── App.tsx, screens/, components/   # React Native app
├── backend.py                        # Flask REST API + MySQL
├── machine_learning.py               # Clustering and recommendation logic
├── nutrition.csv, GymExercisee.csv   # Datasets
└── reset_password.html               # Password-reset page
```

## 🛠️ Tech stack

React Native · Expo · TypeScript · React Navigation · Flask · MySQL · scikit-learn (K-Means, agglomerative clustering) · pandas · Flask-Mail

See also [FitEase](https://github.com/ZaidAther/FitEase), the earlier Flask + SQLite version of the recommender.
