# Schizophrenia Detection Using EEG Signals

Deep learning models (CNN, LSTM and a hybrid CNN–LSTM) that detect schizophrenia from EEG signals, delivered through a Django web application for researchers and clinicians.

**B.Sc. Graduation Project** · Faculty of Computers and Artificial Intelligence, Cairo University · 2023

| Model | Accuracy on unseen data |
|---|---|
| **LSTM** | **91.87 %** |
| CNN | 88.09 % |
| Hybrid (Conv1D + LSTM) | 85.74 % |

📄 Project poster: [`documentation/Poster.pdf`](documentation/Poster.pdf)

---

## Motivation

Schizophrenia is a psychiatric disorder characterised by hallucinations, delusions and difficulty recognising what is real. It affects about 20 million people worldwide. Its diagnosis depends on a long clinical evaluation of the patient's history, behaviour, thoughts and emotions, which makes it subjective and hard to standardise.

EEG records the electrical activity of the brain. Deep learning models can learn abnormal patterns in these signals and support a more objective and earlier diagnosis.

## Objective

1. Build deep learning models that classify EEG recordings as **schizophrenia (SZ)** or **healthy**.
2. Make the models usable through a **web application** where researchers and clinicians upload EEG experiments, choose a model and analyse the results.

## Dataset

- EEG recordings of **81 subjects**. The raw per-subject files were too large to model directly, so we used the provided **`ERPdata`** file, which holds preprocessed event-related potential data for all subjects.
- **746,497 records** and **10 features**: 9 EEG channels plus the time of each sample.
- A **demographic file** provides the label of each subject (`1` = schizophrenia, `0` = healthy).

## Methodology

### Preprocessing
- **Class balancing:** the classes were unbalanced, so the data was **undersampled** to **589,826 records** with an equal number of subjects per class (32 each).
- **Cleaning:** removal of missing values and duplicate records.
- **Scaling:** standardisation to zero mean and unit variance.
- **Reshaping:** the signals were reshaped into **3D and 4D tensors** to match the input of each architecture.

### Models

| Model | Architecture |
|---|---|
| **CNN** | 2 × Conv2D (32 and 64 filters) → MaxPooling (1, 2), with dropout and batch normalisation for regularisation → Flatten → sigmoid output |
| **LSTM** | 4 × LSTM layers, each followed by dropout → Dense layer with sigmoid output |
| **Hybrid** | 2 × Conv1D (64 filters) → 1 × LSTM → Flatten → sigmoid output |

### Evaluation
All models were evaluated on **unseen data** with **accuracy, precision, recall and F1-score**. None of them showed signs of overfitting.

## Results

The **LSTM** model performed best with **91.87 %** accuracy, followed by the CNN (88.09 %) and the hybrid model (85.74 %). This suggests that the temporal dynamics of the EEG signal carry the strongest diagnostic information in this data.

## Web Application

A web interface for running EEG experiments with the trained models.

**Features**
- Sign-up with email verification, and login
- Create a new experiment and upload a CSV file of EEG signals
- Choose one of the trained models
- Display the results and the history of previous experiments

**Tech stack**

| Layer | Technologies |
|---|---|
| Frontend | HTML, CSS, JavaScript, Bootstrap |
| Backend | Python, Django |
| Deep learning | TensorFlow, Keras |

## Repository Structure

```
.
├── README.md
└── documentation/
    └── Poster.pdf          # project poster
```

## Source Code

The full project source code (models and web application) is available in the team's original repository:
[Mohamed3Saleh/Schizophrenia-detection-using-EEG-signals](https://github.com/Mohamed3Saleh/Schizophrenia-detection-using-EEG-signals) (stored as an archive with Git LFS).

## Team

- Menna Mostafa
- Mahmoud Emad
- Abdullah Mahmoud
- Mohamed Ahmed
- Amr Mohamed

**Supervisors:** Dr. Ahmed Farouk, Dr. Eman Hossni, Eng. Sara El-Nady

Faculty of Computers and Artificial Intelligence, Cairo University
