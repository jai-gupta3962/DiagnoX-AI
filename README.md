# DiagnoX AI

AI-powered symptom-based disease prediction with safe self-care guidance.

## Project overview
DiagnoX AI is an educational prototype that maps user-selected symptoms to a predicted disease category using a Random Forest model and displays related self-care guidance.

- 132 symptom features
- 41 disease classes
- Flask and Streamlit application entry points
- HTML, CSS and JavaScript frontend assets
- CSV-based symptom and recommendation data

## Repository safety
This source-only repository intentionally excludes:
- Local user/account records such as `users.csv`
- Local environment files and secrets
- Generated model binaries (`.pkl`, `.pickle`, `.joblib`)
- Python cache files and other generated artefacts

Train or provide model artefacts locally using the project training script before running the inference application.

## Setup
1. Create and activate a Python virtual environment.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Review the data notes in `data/README.md`.
4. Train the model using the project training script.
5. Choose the Flask or Streamlit entry point after checking its model/data paths.

## Important security and health notice
The supplied Flask implementation currently stores passwords as plain text in its local CSV account store. Do not use real credentials or deploy this code publicly until password hashing, secure session settings, CSRF protection and appropriate security testing are implemented.

This project is an academic/educational prototype, not a medical device, diagnosis service or substitute for professional medical advice. The accuracy reported in project materials is based on a small test sample and is not clinical validation. Do not use its outputs to make treatment decisions.

## Team
- Arpit Tyagi — AI/ML and Backend
- Jai Gupta — Scrum Master; QA and Security
- Daksh Goyal — Frontend and Feature Development

## Course
Agile Software Development — Bennett University
