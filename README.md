# Next Word Prediction using LSTM

##Overview

This project is a Deep Learning application that predicts the next word in a sentence using an LSTM (Long Short-Term Memory) neural network. The model is trained on Shakespeare's *Hamlet* dataset and deployed using Streamlit for an interactive user interface.

---

##Features

- Predicts the next word based on user input.
- Built using TensorFlow/Keras LSTM model.
- Interactive Streamlit web application.
- Uses a trained tokenizer for text preprocessing.
- Clean and simple user interface.

---

##Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Streamlit
- Pickle

---

##Project Structure

```
Next-Word-Prediction-LSTM/
│
├── app.py                 
├── experiments.ipynb     
├── hamlet.txt              
├── next_word_lstm.h5       
├── tokenizer.pickle        
├── requirements.txt       
└── README.md               
```

---

##Installation

Clone the repository

```bash
git clone https://github.com/Raghu18704/Next-Word-Prediction-LSTM.git
```

Move into the project directory

```bash
cd Next-Word-Prediction-LSTM
```

Install the dependencies

```bash
pip install -r requirements.txt
```

Run the Streamlit application

```bash
streamlit run app.py
```

---

##Usage

1. Open the Streamlit application.
2. Enter a sequence of words.
3. Click **Predict Next Word**.
4. The model predicts the most likely next word.

---

## Model

- Embedding Layer
- LSTM Layer
- Dense Output Layer
- Trained using categorical cross-entropy loss and Adam optimizer.

---

##Demo

You can add screenshots of your Streamlit application here.

Example:

```
images/demo.png
```

---

##Future Improvements

- Predict multiple next words.
- Use GRU and Transformer models for comparison.
- Improve prediction accuracy with a larger dataset.
- Deploy on Streamlit Community Cloud.

---

##Author

**Raghu Ram**

GitHub: https://github.com/Raghu18704
