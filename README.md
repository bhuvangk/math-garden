# 🌸 Math Garden

A fun and interactive math quiz app where you **draw your answer** on a canvas and an AI model checks if it's correct! Answer enough questions right and watch your garden bloom. 🌻

---

## 🧠 How It Works

1. A random addition question is displayed (e.g. `3 + 2 =`)
2. You draw your answer on the canvas using your mouse or finger (touch supported)
3. Click **Check Answer** — the app uses a TensorFlow.js model to recognize your handwritten digit
4. Get it right → a flower appears in your garden 🌷
5. Get 6 correct answers → your math garden is in full bloom! 🎉

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML / CSS / JS | Frontend UI |
| [TensorFlow.js](https://www.tensorflow.org/js) | Handwritten digit recognition |
| [OpenCV.js](https://docs.opencv.org/4.x/d5/d10/tutorial_js_root.html) | Image preprocessing |
| Canvas API | Drawing input |

---

## 🚀 How to Run

No installation needed!

1. Clone the repository:
   ```bash
   git clone https://github.com/bhuvangk/math-garden.git
   ```
2. Open `index.html` in any modern browser
3. Start drawing your answers!

> ⚠️ Make sure all files and folders are kept together as-is. The TFJS model files must remain in the `TFJS/` folder.

---

## 📁 Folder Structure

```
math-garden/
├── index.html          # Main app page
├── drawing.js          # Canvas drawing logic
├── maths.js            # Question generation & score tracking
├── processing.js       # Image preprocessing & model prediction
├── favicon-16x16.png   # App icon
├── css/
│   └── styles.css      # App styling
├── images/
│   └── background*.svg # Garden background images (unlocked on correct answers)
├── TFJS/
│   ├── model.json      # TensorFlow.js model
│   └── *.bin           # Model weights
├── vendor/
│   └── opencv.js       # OpenCV library
└── notebooks/
    └── *.ipynb         # Jupyter notebooks (model training)
```

---

## 📓 Notebooks

The `notebooks/` folder contains Jupyter notebooks used to **train the digit recognition model** that powers the app.

---

## 👤 Author

**Bhuvan G K**  
B.E. CSE (AIML) — RNSIT, Bengaluru  
GitHub: [@bhuvangk](https://github.com/bhuvangk)
