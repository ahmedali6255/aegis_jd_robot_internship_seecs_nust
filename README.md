# AEGIS-JD: Object Detection & PID Tracking Module

<p align="center">
  <img src="images/jd-robot.jpg" alt="EZ-Robot JD humanoid used in the AEGIS-JD project" width="320">
  <br>
  <em>The EZ-Robot JD humanoid used in AEGIS-JD</em>
</p>

This repository contains **my individual contribution** to AEGIS-JD (Autonomous Engagement & Guardian Intelligence System), a multi-modal control system for the EZ-Robot JD Humanoid, built during my robotics internship as part of a 5-member team.

The full platform combines object detection, gesture/emotion/pose control, speech control, conversational AI, facial recognition, and a security gate. **This repo covers only the module I built: real-time object detection, AI-based target reasoning, and PID-based servo tracking.**

## My Contribution

I designed and implemented everything in this repo (`object_finder.py`, `yolo_detector.py`, `pid_controller.py`, `vision.py`, `coco_classes.py`, `ARC_SCRIPT.py`), including:

- The YOLOv8 detection pipeline and object-position extraction
- The Gemini-based reasoning layer (target extraction from natural language, and spoken location descriptions)
- A PID controller and its use in the pan/tilt centering logic
- The file-based IPC link between Python and Synthiam ARC
- The ARC-side script that drives the robot's head, arm, and RGB LED effects

## What It Does

Given a spoken or typed command like *"find my bottle"*, the robot:

1. Uses **Gemini** to work out which object the user means
2. **Scans its surroundings** with a pan/tilt sweep, running **YOLOv8** on a frame at each position
3. Once the object is found, uses a **PID-driven correction loop** to center the camera on it
4. Asks **Gemini** to describe where the object is in a short, natural sentence
5. **Speaks** the result through the robot and points at the object with its arm

If Gemini is unreachable, target extraction falls back to offline keyword matching against the COCO class list, so basic commands still work without internet.

## How It Works

```
Voice / typed command
        |
        v
  object_finder.py  --(Gemini)-->  target object (must be a COCO class)
        |
        |  writes trigger / servo / arm / led / speak files
        v
   ARC_SCRIPT.py (inside Synthiam ARC)  -->  camera snapshot + JD servos, LEDs, speech
        |
        |  snapshot.jpg
        v
  yolo_detector.py (YOLOv8, local)  -->  detections + pixel positions
        |
        v
  pid_controller.py  -->  pan/tilt corrections until the object is centered
```

Python and ARC communicate through plain text files in a shared folder (`trigger.txt`, `ready.txt`, `servo.txt`, `arm.txt`, `led.txt`, `speak.txt`, `command.txt`). Python writes a request, and the ARC script polls the files and acts on them.

## Files

| File | Purpose |
|---|---|
| `object_finder.py` | Main orchestrator: ties detection, reasoning, and PID tracking together |
| `yolo_detector.py` | Runs YOLOv8 on captured frames; returns detected objects and positions |
| `pid_controller.py` | Reusable PID controller for smooth servo tracking |
| `vision.py` | Gemini integration: target extraction and location description, plus the offline fallback |
| `coco_classes.py` | The 80 object classes YOLOv8 can recognize |
| `ARC_SCRIPT.py` | Runs inside Synthiam ARC; reads command files and drives the head, arm, and RGB LED effects |
| `requirements.txt` | Python dependencies |

## Tech Stack

- **Object detection:** YOLOv8 nano (Ultralytics), local inference, no internet required
- **AI reasoning:** Google Gemini API (`google-genai` SDK, `gemini-flash-latest`)
- **Control:** PID controller with hand-tuned Kp/Ki/Kd and a per-step safety clamp
- **Hardware bridge:** File-based IPC between Python and Synthiam ARC
- **Language:** Python
- **Platform:** Windows. `object_finder.py` uses `msvcrt` for non-blocking keyboard input as a backup to voice commands. `yolo_detector.py` and `pid_controller.py` have no Windows-specific dependencies.

## Setup

1. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
2. Copy `.env.example` to `.env` and add your Gemini API key(s):
   ```
   GEMINI_API_KEY_SEARCH=your_key_here
   GEMINI_API_KEY_LOCATION=your_key_here
   ```
   Both variables are required by `vision.py`; you can use the same key for both.
3. Edit `SHARED_DIR` in **both** `object_finder.py` and `ARC_SCRIPT.py` to point to a folder on your machine. This is where Python and ARC exchange files. Also set `PICTURES_FOLDER` in `ARC_SCRIPT.py` to the folder where ARC's Camera Snapshot skill saves photos.
4. The YOLOv8 model (`yolov8n.pt`) downloads automatically on first run.
5. In Synthiam ARC, add the **Camera Snapshot** skill to your project, paste `ARC_SCRIPT.py` into the script editor, and run it (Alt-R). Leave it running.
6. Run the finder:
   ```
   python object_finder.py
   ```

Without a connected JD robot, `object_finder.py` has no hardware to drive, but `yolo_detector.py` and `pid_controller.py` can be tested on their own.

## Known Limitations

This is a working prototype built for a live robot demo, and some trade-offs were deliberate:

- **File-based IPC.** Polling shared text files is simple and easy to debug, but it is slower and less robust than a socket connection, and writes are not atomic.
- **PID gains are hand-tuned.** Kp/Ki/Kd were tuned by hand on the real robot rather than derived from the camera's field of view, and the loop runs once per captured photo, not at a fixed rate. Tracking is therefore step-wise rather than continuous.
- **Fixed waits.** Servo movement and speech use fixed delays rather than completion feedback, so a full scan takes several seconds per position.
- **Coarse scan pattern.** The search covers five head positions (center, left, right, up, down), not a full sweep.
- **Simple offline fallback.** Without internet, target extraction is plain keyword matching, so only straightforward phrasing like "find my bottle" is handled.
- **Limited object set.** Only the 80 COCO classes can be searched for.
- **Windows only** for the full pipeline (ARC and `msvcrt` keyboard input).
- **No automated tests or logging.** Verification was done on the physical robot, and output is printed to the console.

## About the Full Project

AEGIS-JD was built by a 5-member team during a robotics internship:

- **Object Detection & PID Servo Control:** this repo (my contribution)
- **Gesture, Emotion, Pose & Speech Control, System Integration:** teammate contribution
- **Facial Recognition & Security Gate:** teammate contribution
- **Conversational AI ("Ask JD"):** teammate contribution

In the full system, `object_finder.py` also calls a face-recognition module built by a teammate. That module is not included here, so this repo runs standalone without it.

## Author

**Ahmed Ali**
Electrical Engineering Student | Tech Enthusiast
LinkedIn: [www.linkedin.com/in/ahmedali88](https://www.linkedin.com/in/ahmedali88)
