<div align="center">

# 🧠 Age & Gender Prediction

**Upload a face photo and get an estimated age and gender, powered by a CNN.**

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.18-FF6F00?logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-3.x-D00000?logo=keras&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-App-FF4B4B?logo=streamlit&logoColor=white)

</div>

## ✨ Features
- Age and gender prediction from a single image
- Simple drag-and-drop web app (JPG, JPEG, PNG)
- Training notebook included

## ⚙️ How It Works
`Image → Grayscale → 128×128 → Normalize → CNN → Age + Gender`

## 📂 Dataset
[UTKFace](https://susanqq.github.io/UTKFace/) (non-commercial research use). Labels come from filenames: `age_gender_race_date.jpg`.

Place the images in a `UTKFace/` folder. The dataset is not included in this repository.

## 🚀 Quick Start
```bash
git clone https://github.com/Mujahid1214/-Age-Gender-Prediction-using-CNN
cd <repo-folder>
python -m venv venv
venv\Scripts\activate        # macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
```

Run `Gender-Age-Prediction.ipynb` to train and save `model.pkl`, then:

```bash
python -m streamlit run app.py
```

## 📁 Structure
```
├── app.py                        # Streamlit app
├── Gender-Age-Prediction.ipynb   # Training notebook
├── requirements.txt
└── README.md
```

## ⚠️ Limitations
- Predictions are estimates and can be wrong or biased.
- Works best on clear, cropped, front-facing photos.
- For learning only, not for identity or eligibility decisions.

## 👤 Author
**Mujahid Hussain**, Full Stack AI Engineer
[GitHub](https://github.com/Mujahid1214) · [LinkedIn](https://www.linkedin.com/in/mujahid-hussain-b20518226)
