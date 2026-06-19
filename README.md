# BlinkControl 👁️🖐️ — Hands-Free Browser Control

BlinkControl is a Chrome extension that lets you control your browser using **eye blinks** and **hand gestures** — no mouse, no keyboard. It runs entirely **client-side** using on-device computer vision, meaning no video data ever leaves your machine.

Built as a Minor Project at **MANIT Bhopal**, BlinkControl combines real-time facial landmark tracking and gesture recognition to create an accessible, privacy-first hands-free browsing experience. The project's methodology and results are documented in an accompanying **IEEE research paper**.

---

## 📸 Screenshots

**Dashboard UI — Idle State**

![BlinkControl Dashboard](/screenshots/dashboard-ui.png)

*Clean control panel showing camera feed area, status indicators, and the full gesture/blink command reference.*

**Live in Action**

![BlinkControl Live Demo](screenshots/live-demo.png)

*Real-time camera feed actively tracking face and hand landmarks while browsing — status shows "running" with the last detected gesture displayed live.*

---

## ✨ Features

- **Blink-to-Click** — Intentional eye blinks are detected and mapped to browser actions.
- **Hand Gesture Recognition** — Finger-count and swipe gestures mapped to navigation and cursor control.
- **Adaptive Calibration** — Automatically tunes detection thresholds per user to reduce false triggers from natural blinking and varied lighting conditions.
- **100% Client-Side Inference** — No server calls, no data transmission. Everything runs locally in your browser via WebAssembly.
- **Low Latency** — Real-time response suitable for everyday browsing.

### 🎮 Gesture & Blink Command Reference

| Gesture / Blink | Action |
|---|---|
| ✋ 3 Fingers | Scroll Up |
| ✌️ 2 Fingers | Scroll Down |
| ☝️ 1 Finger Move | Control Cursor |
| 👋 Hand Swipe Left | Navigate Back |
| 👋 Hand Swipe Right | Navigate Forward |
| 🤏 Pinch | Click at Cursor |
| 👁️👁️ Double Blink | New Tab |
| 👁️ Long Blink | Reload |
| 😉 Left Wink | Next Tab |
| 😉 Right Wink | Close Tab |

> 💡 **Tip:** Keep your face and at least one hand visible to the camera, and let calibration finish before using gestures — this is shown directly in the dashboard's instructions banner.

---

## 🧠 How It Works

1. **Face & Hand Tracking** — Uses MediaPipe's `FaceLandmarker` and `GestureRecognizer` models (compiled to WebAssembly) to track facial landmarks and hand positions from the webcam feed in real time.
2. **EAR-Based Blink Detection** — Computes the **Eye Aspect Ratio (EAR)** from eye landmarks every frame. A sharp, sustained drop in EAR signals a blink.
3. **Finite State Machine (FSM)** — The EAR signal is fed into a finite state machine that distinguishes an *intentional* blink (a deliberate command) from natural, involuntary blinking, based on duration and pattern.
4. **Gesture Classification** — Hand landmarks are classified into predefined gestures, which are mapped to specific browser actions.
5. **Adaptive Calibration** — On startup (or on demand), the system calibrates EAR thresholds to the current user and lighting conditions, improving accuracy across different people and environments.
6. **Action Dispatch** — Recognized blinks/gestures are translated into Chrome extension API calls (click, scroll, tab switch, etc.) to control the browser.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Computer Vision | MediaPipe `FaceLandmarker`, MediaPipe `GestureRecognizer` |
| Runtime | WebAssembly (WASM) — for fast, client-side ML inference |
| Extension Platform | Chrome Extension APIs (Manifest V3) |
| Core Logic | JavaScript |
| UI | HTML, CSS |
| Build Tooling | npm / bundler (e.g., Webpack or Vite — see `package.json`) |

---

## 📁 Project Structure

```
BlinkControl/
├── src/                  # Source code (extension logic, FSM, calibration, UI)
│   ├── background.js     # Background service worker
│   ├── content.js        # Content script injected into pages
│   ├── popup/             # Extension popup UI (HTML/CSS/JS)
│   └── vision/            # MediaPipe integration, EAR calculation, gesture logic
├── public/               # Static assets (icons, manifest.json template)
├── dist/                 # ⚙️ Production build output — THIS is what you load into Chrome
├── package.json
├── manifest.json
└── README.md
```

> ⚠️ **Note:** Always load the extension from the `dist/` folder (the built output), **not** the `src/` folder. Chrome needs the compiled/bundled files, not raw source.

---

## 🚀 Setup & Installation

### Prerequisites
- [Node.js](https://nodejs.org/) (v16 or higher recommended)
- npm (comes with Node.js)
- Google Chrome (or any Chromium-based browser — Edge, Brave, etc.)
- A working webcam

### Step 1 — Clone or Download the Repository

```bash
git clone https://github.com/YOUR_USERNAME/BlinkControl.git
cd BlinkControl
```

Or click **Code → Download ZIP** on GitHub and extract it locally.

### Step 2 — Install Dependencies

```bash
npm install
```

### Step 3 — Build the Extension

```bash
npm run build
```

This generates a production-ready bundle inside the **`dist/`** folder. This is the folder Chrome will actually load.

### Step 4 — Load the Extension into Chrome

1. Open Chrome and go to: `chrome://extensions`
2. Toggle **Developer mode** ON (top-right corner).
3. Click **Load unpacked**.
4. Select the **`dist/`** folder from the project directory (not the root folder, not `src/`).
5. BlinkControl should now appear in your extensions list with its icon in the toolbar.

### Step 5 — Grant Permissions & Calibrate

1. Click the BlinkControl icon in the Chrome toolbar.
2. Grant **camera access** when prompted.
3. Run the **calibration step** (look at the screen normally, blink naturally a couple of times) so the system can adapt its EAR threshold to you.
4. Start browsing hands-free! 🎉

---

## 🔄 Development Mode (Live Reload)

If you want to make changes and see them reflected without rebuilding manually every time:

```bash
npm run dev
```

Then reload the extension from `chrome://extensions` (click the refresh icon on the BlinkControl card) after each change.

---

## 🧪 Troubleshooting

| Issue | Fix |
|---|---|
| Extension doesn't appear after "Load unpacked" | Make sure you selected the `dist/` folder, not the project root or `src/`. |
| Camera not detected | Check site/browser permissions: `chrome://settings/content/camera`. |
| Too many false blink triggers | Re-run calibration; ensure good, even lighting on your face. |
| Gestures not recognized | Make sure your hand is fully visible in the webcam frame, well-lit, and not too close/far from the camera. Check the gesture reference table above for correct finger counts/swipes. |
| Build fails | Delete `node_modules` and `package-lock.json`, then run `npm install` again. |

---

## 👥 Team

Developed as a B.Tech Minor Project at **MANIT Bhopal**, under the guidance of **Prof. Ramesh Thakur**.

- Hemant
- Avaneet Kumar
- Nidhi Singh Thakur
- Qaseema Fatima Rizvi

---

## 📄 Research Paper

This project's design, methodology, and evaluation are documented in an **IEEE research paper** detailing the blink-detection FSM, calibration approach, and gesture recognition pipeline.

---

## 📜 License

This project was developed for academic purposes as part of the MANIT Bhopal curriculum. Add a license here (e.g., MIT) if you intend to open-source it for public use.

---

## 🙌 Acknowledgements

- [MediaPipe](https://developers.google.com/mediapipe) by Google for the FaceLandmarker and GestureRecognizer models.
- MANIT Bhopal, Department of CSE, for project guidance and support.