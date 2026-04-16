# PyPower Project - Emotion Detection using AI

## Emotion Detection

# 🎭 Emotion Detection using AI

This project detects human emotions in real-time using a webcam. It uses a pre-trained deep learning model and OpenCV for face detection.

---

## 🚀 Features

* Real-time emotion detection
* Face detection using Haarcascade
* Deep learning model (.h5)
* Works with webcam
* Displays emotion label on screen

---

## 📂 Project Structure

```
Emotion-Detection-master/
│
├── venv/                          # Virtual Environment (auto-created)
├── Emotion_Detection.h5           # Trained model
├── haarcascade_frontalface_default.xml
├── test.py                        # Main file (run this)
├── train.py                       # Model training (optional)
├── README.md                      # This file
```

---

## ⚙️ Requirements

* Python **3.10**
* pip

---

## 🛠️ Setup Instructions (Step-by-Step)

### 1️⃣ Clone or Download Project

Download or extract the project folder.

---

### 2️⃣ Open in VS Code

* Open VS Code
* Click **File → Open Folder**
* Select the project folder

---

### 3️⃣ Open Terminal

Shortcut:

```
Ctrl + `
```

---

### 4️⃣ Create Virtual Environment

```bash
python -m venv venv
```

---

### 5️⃣ Activate Virtual Environment

```bash
.\venv\Scripts\Activate.ps1
```

You should see:

```
(venv)
```

---

### 6️⃣ Install Dependencies

```bash
pip install tensorflow==2.10 keras==2.10 numpy==1.23.5 opencv-python
```

⏳ Wait until installation completes.

---

### 7️⃣ Fix Imports (IMPORTANT)

Open `test.py` and make sure imports are:

```python
from tensorflow.keras.models import load_model
from tensorflow.keras.preprocessing.image import img_to_array
from tensorflow.keras.preprocessing import image
import cv2
import numpy as np
```

❌ Do NOT use:

```
from keras...
```

---

### 8️⃣ Run the Project

```bash
python test.py
```

---

## 🎯 Output

* Webcam will open 🎥
* Face will be detected
* Emotion label will appear:

  * Angry
  * Happy
  * Neutral
  * Sad
  * Surprise

---

## 🛑 How to Stop

Press:

```
Ctrl + C
```

OR press:

```
Q (if implemented in code)
```

---

## ⚠️ Common Issues & Fixes

### ❌ TensorFlow not found

👉 Run:

```bash
pip install tensorflow==2.10
```

---

### ❌ Camera not opening

Change:

```python
cap = cv2.VideoCapture(0)
```

to:

```python
cap = cv2.VideoCapture(1)
```

---

### ❌ Import errors

👉 Always use:

```
tensorflow.keras
```

---

## 🧠 Tech Stack

* Python
* TensorFlow / Keras
* OpenCV
* NumPy

---

## 📌 Notes

* Works best with good lighting
* Model accuracy depends on training data
* GPU not required (CPU works fine)

---

## 🚀 Future Improvements

* Convert to web app (Flask)
* Improve accuracy with better dataset
* Add more emotions
* Deploy online

---

- Kaggle Dataset :- https://www.kaggle.com/c/challenges-in-representation-learning-facial-expression-recognition-challenge/data.

- Use train.py file to train the model.

- Change the number of classes according to you.

- Do Experiment with different pre-trained models.

- Execute the test.py file to run the Emotion Detection.

- Enjoy Deep Learning.

## The detailed tutorial is available in this video. Please do refer for better understanding.

- https://youtu.be/PulKlAZRoAY
