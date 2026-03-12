<div align="center">

# 🧠 FACE READER — Emotion Detector

**Real-time AI-powered facial emotion detection that runs entirely in your browser. No server. No install. Just open and go.**

[![GitHub Stars](https://img.shields.io/github/stars/engrmaziz/emotion-detector?style=for-the-badge&logo=github&color=FFD700)](https://github.com/engrmaziz/emotion-detector/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/engrmaziz/emotion-detector?style=for-the-badge&logo=github&color=00FFB2)](https://github.com/engrmaziz/emotion-detector/forks)
[![License: MIT](https://img.shields.io/badge/License-MIT-brightgreen?style=for-the-badge)](LICENSE)
[![JavaScript](https://img.shields.io/badge/JavaScript-Modern-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![TensorFlow.js](https://img.shields.io/badge/TensorFlow.js-Powered-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](https://www.tensorflow.org/js)
[![WebRTC](https://img.shields.io/badge/WebRTC-Live%20Camera-333333?style=for-the-badge&logo=webrtc&logoColor=white)](https://webrtc.org/)

</div>

---

## 📖 Overview

**Emotion Detector** is a zero-dependency, browser-native AI application that reads your facial expressions in real time and classifies them into one of **7 human emotions**. It leverages **face-api.js** (built on TensorFlow.js) to run deep-learning inference directly on your device — no data ever leaves your browser.

> Open `index.html` → allow camera → watch the AI read your face. That's it.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🎥 **Real-time Detection** | Continuous frame-by-frame emotion analysis via your webcam |
| 🤖 **On-Device AI** | TensorFlow.js models run locally — zero cloud calls, zero latency |
| 🎭 **7 Emotion Classes** | Happy · Sad · Angry · Surprised · Fearful · Disgusted · Neutral |
| 📊 **Emotion Spectrum** | Live confidence bars showing probability for each emotion |
| 📜 **Scan History** | Rolling log of every detected emotion with timestamps |
| 🔒 **Privacy First** | Camera feed never leaves your machine |
| ⚡ **Zero Setup** | Single HTML file — no npm, no pip, no server required |
| 💅 **Cyberpunk UI** | Dark, animated scanner aesthetic with real-time visual feedback |

---

## 🎬 Demo

> **Live Demo:** Open `index.html` in any modern browser (Chrome / Firefox / Edge).

```
1. Open index.html
2. Click "▶ INITIATE SCAN"
3. Allow camera access
4. Watch your emotions get detected in real time
```

### 📸 Screenshot Placeholder

```
┌─────────────────────────────────────────────────┐
│           FACE READER — Emotion Scanner          │
│  ● SCANNING LIVE                                 │
│  ┌──────────────┐   ◈ Emotion Spectrum           │
│  │              │   ████████░░  happy  87%       │
│  │   [webcam]   │   ██░░░░░░░░  neutral 11%      │
│  │              │   █░░░░░░░░░  sad     2%        │
│  └──────────────┘                                │
│       ◼ TERMINATE SCAN                           │
└─────────────────────────────────────────────────┘
```

> 📸 *Add your own screenshots by dropping images into a `screenshots/` folder and updating the paths above.*

---

## 🗂️ Project Structure

```
emotion-detector/
│
└── index.html          # Complete application — UI, styles, and logic in one file
```

The entire project ships as a **single self-contained HTML file** for maximum portability. All AI models are loaded on-demand from a CDN at runtime.

---

## 🛠️ Installation & Setup

### Prerequisites

- A modern web browser (Chrome 100+, Firefox 100+, Edge 100+ — latest versions recommended)
- A working webcam
- An internet connection *(only on first load, to fetch AI model weights from CDN)*

### Option 1 — Open Directly (Simplest)

```bash
# Clone the repo
git clone https://github.com/engrmaziz/emotion-detector.git

# Navigate into the directory
cd emotion-detector

# Open in your browser
open index.html          # macOS
xdg-open index.html      # Linux
start index.html         # Windows
```

### Option 2 — Serve Locally (Recommended for development)

Some browsers restrict camera/webcam APIs on `file://` URLs. Use a local server to avoid this:

```bash
# Using Python (built-in)
python -m http.server 8080

# Using Node.js (npx)
npx serve .

# Using VS Code
# Install the "Live Server" extension and click "Go Live"
```

Then visit `http://localhost:8080` in your browser.

---

## 🚀 Usage

1. **Open** the application in your browser using one of the methods above.
2. **Click** the `▶ INITIATE SCAN` button.
3. **Allow** camera permissions when prompted by your browser.
4. **Wait** ~2–3 seconds for the AI models to load (progress bar shown).
5. **Look** at your camera — the scanner will begin detecting your emotion in real time.
6. **View** the live emotion bars and scan history in the right panel.
7. **Click** `◼ TERMINATE SCAN` to stop the camera.

### Detected Emotions

| Emotion | Glyph | Description |
|---|---|---|
| 😄 Happy | `◈` | Smiles, laughter, positive expressions |
| 😢 Sad | `◇` | Downturned mouth, drooping eyes |
| 😠 Angry | `◆` | Furrowed brow, tense jaw |
| 😮 Surprised | `◉` | Wide eyes, raised brows, open mouth |
| 😨 Fearful | `◎` | Tense, alert, wide-eyed expression |
| 🤢 Disgusted | `◐` | Wrinkled nose, raised upper lip |
| 😐 Neutral | `○` | Relaxed, resting face |

---

## 🧰 Tech Stack

| Technology | Role |
|---|---|
| [face-api.js](https://github.com/justadudewhohacks/face-api.js/) | High-level face detection & expression recognition API |
| [TensorFlow.js](https://www.tensorflow.org/js) | Deep learning inference engine (runs in-browser) |
| [WebRTC](https://webrtc.org/) | Real-time camera stream via `getUserMedia` |
| Modern JavaScript | Application logic, detection loop, UI updates |
| HTML5 Canvas | Overlaying face landmarks and detection boxes |
| CSS3 Animations | Cyberpunk scan-line effects, emotion transitions |

---

## 🧬 How It Works

```
Webcam Feed
    │
    ▼
┌─────────────────────────────────────┐
│         face-api.js Pipeline        │
│                                     │
│  1. TinyFaceDetector                │
│     └─► Locate face in frame        │
│                                     │
│  2. FaceLandmark68TinyNet           │
│     └─► Map 68 facial key-points    │
│                                     │
│  3. FaceExpressionNet               │
│     └─► Classify 7 emotion classes  │
└─────────────────────────────────────┘
    │
    ▼
Confidence Scores → UI Bars + History Log
```

### Pipeline Details

1. **Face Detection** — `TinyFaceDetector`, a lightweight SSD-based CNN, locates faces in each video frame.
2. **Landmark Detection** — `FaceLandmark68TinyNet` predicts 68 anatomical key-points (eyes, nose, mouth, jawline) to understand facial geometry.
3. **Expression Recognition** — `FaceExpressionNet` takes the detected face region and outputs a probability distribution across 7 emotion categories.
4. **Rendering** — Results are drawn on an HTML5 Canvas overlay synchronized to the live video feed, with UI panels updating on every frame.

All three models are loaded from a CDN on first use and cached by the browser for subsequent visits.

---

## 🔮 Future Improvements / Roadmap

- [ ] 📷 **Snapshot Export** — Save detected emotion snapshots as images
- [ ] 📈 **Emotion Timeline Chart** — Graph emotions over a session for trend analysis
- [ ] 🌍 **Multi-face Support** — Detect and label emotions for multiple people simultaneously
- [ ] 🎙️ **Voice Mood Correlation** — Cross-reference facial emotion with voice tone analysis
- [ ] 📱 **PWA Support** — Make the app installable as a Progressive Web App
- [ ] 🌐 **i18n / Localization** — Support multiple languages for the UI
- [ ] 🧪 **Unit Tests** — Add Jest-based tests for the detection pipeline utilities
- [ ] 🎨 **Theme Switcher** — Light mode and custom color themes
- [ ] 📊 **Session Statistics** — Aggregate emotion stats with charts at end of session

---

## 🤝 Contributing

Contributions are what make the open-source community amazing! Any contributions you make are **greatly appreciated**.

### How to Contribute

1. **Fork** the repository
2. **Create** a feature branch:
   ```bash
   git checkout -b feature/amazing-feature
   ```
3. **Commit** your changes:
   ```bash
   git commit -m "feat: add amazing feature"
   ```
4. **Push** to the branch:
   ```bash
   git push origin feature/amazing-feature
   ```
5. **Open** a Pull Request

### Guidelines

- Keep changes focused and minimal
- Follow existing code style (vanilla JS, no build tools)
- Test your changes across Chrome, Firefox, and Edge
- Update the README if you add new features

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for more information.

---

## 👤 Author

<div align="center">

**Ahmed Rehan**

[![GitHub](https://img.shields.io/badge/GitHub-engrmaziz-181717?style=for-the-badge&logo=github)](https://github.com/engrmaziz)

*Built with ❤️ and a $0 budget.*

</div>

---

<div align="center">

**⭐ Star this repo if you found it useful!**

FACE READER · ON-DEVICE AI · EMOTION ANALYSIS · ZERO COST

</div>
