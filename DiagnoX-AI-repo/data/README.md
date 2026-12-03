# Local data files

Place the project datasets in this directory before running the application:

- `Training.csv` — symptom features and prognosis labels (not committed; add from your authorised dataset source).
- `Testing.csv` — held-out evaluation data (not committed).

The repository intentionally excludes `users.csv` because it may contain personal account data. The application creates a local users file when a user signs up.

Model `.pkl` files are not committed. Train the model locally using `python model_training.py` after placing the training and testing CSV files in the expected locations. Only load pickle files you generated or otherwise trust.
