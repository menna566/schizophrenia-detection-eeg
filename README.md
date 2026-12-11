<div align="center">

# 🧠 Schizophrenia Detection Using EEG Signals

**Deep learning (CNN · LSTM · Hybrid CNN–LSTM) for schizophrenia detection from EEG signals, delivered through a Django web application for researchers and clinicians.**

B.Sc. Graduation Project · Faculty of Computers and Artificial Intelligence, Cairo University · 2023

![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-FF6F00?logo=tensorflow&logoColor=white)
![Django](https://img.shields.io/badge/Django-4.2-092E20?logo=django&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-UI-7952B3?logo=bootstrap&logoColor=white)

📄 **[Project Poster (PDF)](Poster.pdf)**

</div>

---

## 📌 Overview

Schizophrenia is a psychiatric disorder characterised by hallucinations, delusions and difficulty recognising what is real. It affects about **20 million people worldwide**. Its diagnosis relies on a long clinical evaluation of the patient's history, behaviour, thoughts and emotions, which makes it subjective and hard to standardise.

This project uses **EEG signals** (the electrical activity of the brain) and **deep learning** to support an **objective and early diagnosis**. Researchers and clinicians can upload EEG recordings to a web application, choose a trained model and see the result.

| Model | Accuracy on unseen data |
|---|:---:|
| 🥇 **LSTM** | **91.87 %** |
| CNN | 88.09 % |
| Hybrid (Conv1D + LSTM) | 85.74 % |

---

## 🔄 System Workflow

```mermaid
flowchart LR
    A[(EEG raw data<br/>81 subjects)] --> B[Preprocessing<br/>balance · clean · standardise · reshape]
    B --> C1[CNN]
    B --> C2[LSTM]
    B --> C3[Hybrid CNN-LSTM]
    C1 & C2 & C3 --> D[Evaluation<br/>accuracy · precision · recall · F1]
    D --> E[Django web app]
    E --> F[Clinician / researcher<br/>uploads EEG CSV → gets result]
```

<p align="center"><img src="assets/pipeline.png" width="45%"> <img src="assets/workflow.png" width="50%"></p>

---

## 📊 Dataset

- EEG recordings of **81 subjects**. The raw per-subject files were too large to model directly, so the provided **`ERPdata`** file was used: preprocessed event-related potential (ERP) data for all subjects.
- **746,497 records** and **10 features**: 9 EEG channels plus the time of each sample.
- A **demographic file** gives the label of each subject: `1` = schizophrenia (SZ), `0` = healthy.

## 🧹 Preprocessing

| Step | What was done |
|---|---|
| **Class balancing** | Undersampling to **589,826 records** with an equal number of subjects per class (32 SZ, 32 healthy) |
| **Cleaning** | Removed missing values and duplicate records |
| **Scaling** | Standardisation to zero mean and unit variance |
| **Reshaping** | Reshaped into **3D and 4D tensors** to fit each architecture |

---

## 🏗️ Model Architectures

### CNN
2 × Conv2D (32 and 64 filters) with dropout and batch normalisation → 2 × MaxPooling (1, 2) → Flatten → sigmoid output.

<p align="center"><img src="assets/cnn_architecture.png" width="75%"></p>

### LSTM
4 × LSTM layers, each followed by dropout → Dense layer with sigmoid output.

```mermaid
flowchart LR
    I[EEG sequence] --> L1[LSTM + Dropout] --> L2[LSTM + Dropout] --> L3[LSTM + Dropout] --> L4[LSTM + Dropout] --> O[Dense · sigmoid<br/>SZ / Healthy]
```

### Hybrid CNN–LSTM
2 × Conv1D (64 filters) → 1 × LSTM → Flatten → sigmoid output.

<p align="center"><img src="assets/hybrid_architecture.png" width="90%"></p>

---

## 📈 Results

All models were evaluated on **unseen data** with **accuracy, precision, recall and F1-score**, and none showed signs of overfitting. The **LSTM** performed best (**91.87 %**), which suggests that the **temporal dynamics** of the EEG signal carry the strongest diagnostic information.

<p align="center"><img src="assets/results.png" width="75%"></p>

---

## 💻 Web Application

A Django application where users run EEG experiments with the trained models.

**Features:** sign-up with email verification · login and password reset · user profile · create a new experiment and upload EEG CSV files · choose a model · view the result · experiment history

| Home | Sign in | New experiment |
|:---:|:---:|:---:|
| <img src="assets/app_home.png" width="260"> | <img src="assets/app_signin.png" width="260"> | <img src="assets/app_new_experiment.png" width="260"> |

| Result: Healthy | Result: Schizophrenia |
|:---:|:---:|
| <img src="assets/app_result_healthy.png" width="300"> | <img src="assets/app_result_schizophrenia.png" width="300"> |

### Application architecture

```mermaid
flowchart TB
    U[User browser<br/>HTML · CSS · JS · Bootstrap] --> P[pages app<br/>home · about · contact · sign-up · login · email activation · password reset]
    U --> M[members app<br/>profile · upload EEG CSV · results · history]
    M --> DB[(Database<br/>User · Profile · Experiment)]
    P --> DB
    M --> F[(Uploaded EEG CSV files)]
```

### Tech stack

| Layer | Technologies |
|---|---|
| Deep learning | Python, TensorFlow, Keras |
| Backend | Django 4.2 |
| Frontend | HTML, CSS, JavaScript, Bootstrap |

---

## 🚀 Run Locally

```bash
git clone https://github.com/menna566/schizophrenia-detection-eeg.git
cd schizophrenia-detection-eeg
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt

# configure secrets (see .env.example)
export DJANGO_SECRET_KEY="your-secret-key"
export EMAIL_HOST_USER="your-gmail@gmail.com"
export EMAIL_HOST_PASSWORD="your-gmail-app-password"

python manage.py migrate
python manage.py runserver
```

Open http://127.0.0.1:8000.

## 📁 Repository Structure

```
.
├── Poster.pdf              # project poster
├── README.md
├── manage.py
├── requirements.txt
├── .env.example            # environment variables template
├── project/                # Django settings, URLs, static files (CSS, JS, images)
├── pages/                  # home, about, contact, sign-up, login, email activation
├── members/                # profile, EEG upload, experiments, history
├── templates/              # HTML templates
└── assets/                 # README figures (diagrams, results, screenshots)
```

---

## 👥 Team

**Menna Mostafa** · Mahmoud Emad · Abdullah Mahmoud · Mohamed Ahmed · Amr Mohamed

**Supervisors:** Dr. Ahmed Farouk · Dr. Eman Hossni · Eng. Sara El-Nady

Faculty of Computers and Artificial Intelligence, Cairo University

Original team repository: [Mohamed3Saleh/Schizophrenia-detection-using-EEG-signals](https://github.com/Mohamed3Saleh/Schizophrenia-detection-using-EEG-signals)
