# 🛡️ AI Room Guard Agent

**An autonomous room-security assistant that listens, sees, and talks back.**
Say *"protect my room"* and the agent watches your webcam, recognises trusted people, and confronts unknown visitors with a spoken, multi-level escalation dialogue — saving images and transcripts as evidence.

> Course project · EE 782 (Advanced Topics in Machine Learning), IIT Bombay · Autumn 2025

---

## ✨ Features

| | |
|---|---|
| 🎙️ **Voice activation** | Toggle guard mode with "protect my room" / "stop" (or the `a` key). Speech recognition runs in its own thread so the camera never blocks. |
| 🙂 **Face recognition** | Trusted users are enrolled as 128-d `face_recognition` (dlib) embeddings in `trusted_faces/<name>.npy`. A match threshold of **0.45** was calibrated from known/unknown distance distributions. |
| 🗣️ **3-level escalation** | Unknown face → the agent speaks (Windows SAPI TTS), listens to the reply, classifies it (*cooperative / refusing / suspicious / no response*) and either stands down or escalates. |
| 🚨 **Alarm + evidence** | At the final level an alarm plays and a timestamped frame and full dialogue transcript are written to `evidence/`. |
| 🔒 **Runs locally** | Video, face matching and TTS all run on the machine; no images leave the device. |

## 🧭 How it works

```
 "protect my room" / 'a'
          │
          ▼
 ┌─────────────────────┐    known face    ┌──────────────────┐
 │ Webcam loop (OpenCV) │ ───────────────▶ │ keep monitoring  │
 │ detect → encode →   │                  └──────────────────┘
 │ match embeddings    │
 └─────────┬───────────┘
           │ unknown face
           ▼
 ┌─────────────────────────────────────────────┐
 │ Escalation (up to 3 levels)                  │
 │  L1  "Who are you and why are you here?"     │
 │  L2  "This is not your room. Leave now."     │
 │  L3  "Leave right now. I am recording this." │
 │  speak (SAPI) → listen (ASR) → judge reply   │
 └─────────┬───────────────────────────────────┘
           ▼
   stand down  ─or─  save frame + transcript, sound alarm
```

## 📊 Results

| Module | Metric |
|---|---|
| Voice activation (command recognition) | 100% on the test command set |
| Face recognition (enrolled vs. unknown) | Accuracy **0.90**, Precision **0.95**, F1 **0.913** |

Full evaluation across lighting/angle conditions and a write-up of integration challenges (threading, threshold calibration, TTS engine migration) are in [`Report.ipynb`](Report.ipynb).

## 📁 Repository structure

```
├── Milestone_1_2.ipynb     # Voice activation + face enrollment & evaluation
├── Milestone_3.py          # Full integrated agent (run this)
├── Report.ipynb            # Design report, metrics, challenges
├── REQUIREMENTS/           # requirements.txt, alarm.wav, dlib wheel (Win, Py3.11)
├── trusted_faces/          # Enrolled face embeddings (.npy per user)
└── VIDEOS/                 # Demo + code-walkthrough videos
```

## 🚀 Getting started

> Tested on **Windows 10/11, Python 3.11** (uses Windows SAPI and `winsound`).

```bash
pip install REQUIREMENTS/dlib-19.24.1-cp311-cp311-win_amd64.whl
pip install -r REQUIREMENTS/requirements.txt
```

1. Enroll yourself by running the enrollment cells in `Milestone_1_2.ipynb` (press `s` to save embeddings).
2. Set `ALARM_FILE` in `Milestone_3.py` to `REQUIREMENTS/alarm.wav`.
3. Run:
   ```bash
   python Milestone_3.py
   ```
4. Say **"protect my room"** to arm, **"stop"** to disarm.

## 🎥 Demo

- Agent working + code explanation: see [`VIDEOS/`](VIDEOS/)
- Milestone 1 video: [Google Drive](https://drive.google.com/file/d/1ZL3rC-L0zES1X_LUri9LVKItdQm0SIio/view?usp=sharing)
- Code walkthrough: [Google Drive](https://drive.google.com/file/d/1YYbtVik3EH-5FPo8l6rsuMbjJui_xlgu/view?usp=sharing)

## 🧰 Tech stack

`Python` · `OpenCV` · `face_recognition (dlib)` · `SpeechRecognition` · `Windows SAPI (pywin32)` · `NumPy` · `threading`
