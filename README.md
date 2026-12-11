# (☞ﾟヮﾟ)☞ computer control with hand gestures ☜(ﾟヮﾟ☜)

![Platform](https://img.shields.io/badge/platform-Windows-pink) ![Python](https://img.shields.io/badge/python-3.10%20%7C%203.11-lightpink)

**control your computer with just your hands!** show a hand sign to your webcam and the app mutes your music, turns up the volume, skips to the next slide or shows your desktop. no keyboard, no mouse needed.

<p align="center">
<img width="700" alt="app screenshot" src="Image/screenshot.png" />
</p>

## table of contents

- [features](#features)
- [requirements](#requirements)
- [installation](#installation)
- [how to use](#how-to-use)
  - [the red line](#the-red-line)
  - [tips](#tips)
- [how it works](#how-it-works)
  - [adding new gestures](#adding-new-gestures)
- [privacy](#privacy)
- [future enhancements](#future-enhancements)
- [origin](#origin)

## features

-  **11 hand gestures** - media, screen and slide controls with a single hand sign
-  **real-time hand tracking** - MediaPipe finds your hand and draws its landmarks live
-  **custom trained model** - a CNN classifies the cropped hand image
-  **gesture guide** - all gestures and their commands are shown next to the camera
-  **latest predictions** - the last 3 triggered commands are shown with your hand image
-  **responsive window** - the layout scales nicely in normal size and fullscreen
-  **runs locally** - everything happens on your own computer

## requirements

- **OS:** Windows 10/11
- **Python:** 3.10 or 3.11 (tested with 3.11.9)
- **webcam**
- **brightness control:** laptop screen, or an external monitor with DDC/CI enabled

## installation

1. clone the repository
   ```powershell
   git clone https://github.com/kub-k/computer-control-with-hand-gestures.git
   cd computer-control-with-hand-gestures
   ```
2. create and activate a virtual environment with python 3.11
   ```powershell
   py -3.11 -m venv .venv
   Set-ExecutionPolicy -Scope Process Bypass
   .\.venv\Scripts\Activate.ps1
   ```
3. install the dependencies
   ```powershell
   pip install -r requirements.txt
   ```
4. run the app (from the project folder)
   ```powershell
   python interfacewithcommands.py
   ```

## how to use

1. run the program
2. check the gesture guide to see which gestures you can use
3. raise your hand above the red line and show a gesture
4. the app detects your hand sign and runs the matching command
5. the last 3 commands appear under the camera with your hand image, each new one on the left of the previous ones

<p align="center">
<img width="450" alt="gesture guide" src="Image/gesture.png" />
</p>

### the red line

there is a red line on the camera view. gestures are only detected when the center of your hand is **above** the line. below it, your hand is still tracked but no command runs, so resting your hand on the desk or keyboard won't trigger anything by accident.

### tips:
- use your right hand, the model was trained with right-hand gestures
- hold the gesture steady for a moment, a command only runs when the model is more than 80% sure
- after a command runs, the app waits a short moment before detecting the next one
- good lighting and a plain background help a lot
- commands act on the active window, so open your slides or player first

## how it works

```
webcam frame -> MediaPipe hand tracking -> crop the hand -> CNN (128x128) -> command
```

| step | file | description |
|------|------|-------------|
| **collect** | `takepicture.py` | takes a photo every second for the selected gesture folder |
| **prepare** | `dataprep.py` | finds the hand, draws landmarks, crops and resizes to 128x128 |
| **train** | `train.py` | trains a small CNN and saves `hand_sign_model.h5` |
| **run** | `interfacewithcommands.py` | live detection, prediction and commands |

commands use `pycaw` for volume, `screen-brightness-control` for brightness, `pyautogui` for media and slide keys, and the Windows API for maximize / restore.

### adding new gestures

new gestures can be added by collecting photos and retraining the model. the training pipeline (`takepicture.py`, `dataprep.py`, `train.py`) is included but has not been tested in this repository yet.

## privacy

the app runs entirely on your computer. camera frames are only processed in memory and are not saved or sent anywhere.

## future enhancements

planned improvements:
- [ ] fix the color channel order (RGB / BGR) between training and live prediction
- [ ] confirm a gesture over several frames to avoid false triggers
- [ ] place the red line relative to the camera height
- [ ] test the training pipeline for adding new gestures

## origin

this project was originally built as a group project by **The Last Aibenders**. <a href="https://github.com/IKBAL812/Computer-Control-With-Hand-Gestures"><ins>original repository</ins></a>

this repository continues the project with my own improvements.

## **have fun controlling your computer with your hands!** ✋✨
