# Next Word Prediction With LSTM

Streamlit web app that predicts the next word in a sequence using a trained LSTM model. The model and tokenizer are pre-trained on a text corpus (Hamlet in this repo) and loaded at runtime.

![App Screenshot](assets/screenshot.png)

## Features
- LSTM-based next-word prediction
- Early-stopping trained model artifact included
- Simple Streamlit UI for interactive inference

## Project Structure
- `app.py` - Streamlit app for inference
- `next_word_lstm.h5` - Trained LSTM model used by the app
- `next_word_lstm_model_with_early_stopping.h5` - Alternate model (early stopping)
- `tokenizer.pickle` - Fitted tokenizer
- `hamlet.txt` - Training corpus
- `experiemnts.ipynb` - Model training experiments

## Setup
1) Create and activate a virtual environment (recommended).
2) Install dependencies:

```bash
pip install -r requirements.txt
```

## Run the App
```bash
streamlit run app.py
```

Then open the local URL shown in your terminal (typically `http://localhost:8501`).

## Usage
1) Enter a short sequence of words.
2) Click **Predict Next Word**.
3) The app displays the predicted next word.

## Notes
- `app.py` currently loads `next_word_lstm.h5`. If you want to use the early-stopping model, update the filename in `app.py`.
- Make sure `tokenizer.pickle` is present in the same directory as `app.py`.

## Screenshot
Save the provided UI screenshot as `assets/screenshot.png` to render the image above.

