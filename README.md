# AI Room Guard Agent

A room-monitoring assistant that runs on a laptop webcam and microphone. Once armed by voice, it checks every face it sees against a set of enrolled users. If it finds someone it does not recognise, it questions them through a short spoken dialogue and escalates if the answers are unsatisfactory. The final level sounds an alarm and saves a frame and a transcript as evidence.

Course project, EE 782 (Advanced Topics in Machine Learning), IIT Bombay, Autumn 2025.

## Overview

- **Voice control.** Saying "protect my room" arms the agent and "stop" disarms it (the `a` key also toggles it). Speech recognition runs on a separate thread so that the video loop is never blocked.
- **Face recognition.** Trusted users are stored as 128-dimensional `face_recognition` (dlib) embeddings in `trusted_faces/<name>.npy`. A face counts as a match below a distance of 0.45. This threshold was chosen from the distance distributions of known and unknown faces.
- **Escalation.** For an unknown face the agent speaks a prompt (Windows SAPI), listens to the reply and labels it as cooperative, refusing, suspicious or no response. It then either stands down or moves to the next level, up to three levels:
  1. "Who are you and why are you here?"
  2. "This is not your room. Leave now."
  3. "Leave right now. I am recording this."
- **Evidence.** At the last level an alarm plays, and a timestamped frame and the full dialogue transcript are written to `evidence/`.
- **Local processing.** Video, face matching and speech synthesis all run on the machine, and no images are uploaded.

## Results

| Component | Result |
|---|---|
| Voice command recognition | 100% on the test command set |
| Face recognition (enrolled vs. unknown) | Accuracy 0.90, precision 0.95, F1 0.913 |

`Report.ipynb` covers the evaluation under different lighting and camera angles. It also describes the integration problems that came up along the way: threading, threshold calibration and the change of TTS engine.

## Repository layout

| Path | Contents |
|---|---|
| `Milestone_1_2.ipynb` | Voice activation, face enrollment and evaluation |
| `Milestone_3.py` | The complete agent |
| `Report.ipynb` | Design notes, metrics and integration issues |
| `REQUIREMENTS/` | `requirements.txt`, `alarm.wav` and a dlib wheel for Windows / Python 3.11 |
| `trusted_faces/` | Enrolled face embeddings, one `.npy` file per user |
| `VIDEOS/` | Demo and code walkthrough |

## Setup

Tested on Windows 10/11 with Python 3.11. The agent uses Windows SAPI and `winsound`, so it does not run on other platforms without changes.

```bash
pip install REQUIREMENTS/dlib-19.24.1-cp311-cp311-win_amd64.whl
pip install -r REQUIREMENTS/requirements.txt
```

1. Enroll yourself with the enrollment cells in `Milestone_1_2.ipynb` (press `s` to save the embedding).
2. Set `ALARM_FILE` in `Milestone_3.py` to `REQUIREMENTS/alarm.wav`.
3. Run `python Milestone_3.py`. Say "protect my room" to arm and "stop" to disarm.

## Demo videos

- Agent demo and code explanation: [`VIDEOS/`](VIDEOS/)
- Milestone 1: [Google Drive](https://drive.google.com/file/d/1ZL3rC-L0zES1X_LUri9LVKItdQm0SIio/view?usp=sharing)
- Code walkthrough: [Google Drive](https://drive.google.com/file/d/1YYbtVik3EH-5FPo8l6rsuMbjJui_xlgu/view?usp=sharing)

## Dependencies

Python, OpenCV, face_recognition (dlib), SpeechRecognition, pywin32 (SAPI), NumPy.
