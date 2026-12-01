# Sign It

**A real-time, gesture-controlled reaction game built with Python, computer vision, and Unity.**

Inspired by Bop It, Sign It shows a hand sign that you have to match with your own hand on a webcam before the timer runs out. Python recognizes your gestures live and streams them over UDP to a Unity game that handles gameplay and scoring.

![Sign It gameplay: the Python camera feed recognizes a Thumbs Up while the Unity game shows the target gesture, the player's gesture, the timer, and the score](signit.png)

## How It Works
```
Camera ──> OpenCV ──> MediaPipe Gesture Recognizer ──(UDP)──> Unity Game
```
- **`hand-python`**: OpenCV captures the webcam feed, and MediaPipe tracks the hand landmarks and classifies the gesture. The result is sent to Unity on every frame.
- **`hand-unity`**: shows the target gesture, runs the timer and score, and checks for a match. A gesture has to be confirmed 50 times before it counts, which filters out false positives.

**Supported gestures:** Open Palm, Victory, Closed Fist, Thumbs Up, Thumbs Down, I Love You, Pointing Up

## How to Run
1. Start the gesture recognition (needs `opencv-python` and `mediapipe`):
   ```bash
   cd hand-python/src
   python3 hand-python.py
   ```
2. Open `hand-unity` in Unity 6 and press Play.
3. Match the gesture on the left. The hand on the right shows what was detected.

## Technologies
Python · OpenCV · MediaPipe · Unity / C# · UDP Sockets
