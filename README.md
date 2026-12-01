# Sign It

**A real-time, gesture-controlled reaction game built with Python, computer vision, and Unity.**

Inspired by Bop It, Sign It shows you a hand sign and asks you to match it with your own hand in front of a webcam before the timer runs out. A Python process tracks your hand and recognizes gestures live, then streams the results over UDP to a Unity game that handles gameplay, scoring, and visuals.

![Sign It gameplay: the Python camera feed recognizes a Thumbs Up while the Unity game shows the target gesture, the player's detected gesture, the timer, and the score](signit.png)

*Left: the Python/OpenCV window, with MediaPipe hand landmarks and the detected gesture with its confidence score. Right: the Unity game, with the target gesture, the player's current gesture, the time left, and the score.*

## Highlights
- **Real-time hand tracking**: OpenCV captures the webcam feed and MediaPipe's Gesture Recognizer runs in live-stream mode, drawing all 21 hand landmarks and their connections on every frame.
- **Cross-language communication**: Python and Unity (C#) run as separate processes and talk over a lightweight UDP socket on `localhost:5005`.
- **Reliable input detection**: a gesture only counts as a match after it has been confirmed across 50 consecutive readings, which filters out flicker and false positives from the recognizer.
- **Full game loop**: a main menu, randomized target gestures, a countdown timer, and score tracking, all built in Unity.

## Supported Gestures
Open Palm · Victory · Closed Fist · Thumbs Up · Thumbs Down · I Love You · Pointing Up

## How It Works
The project has two main components:

**`hand-python`: gesture recognition**
- OpenCV captures and mirrors live video from the camera.
- MediaPipe detects the hand landmarks and classifies the gesture.
- The top recognized gesture is sent to Unity on every frame over UDP.

**`hand-unity`: the game**
- Receives gesture data from Python on a UDP listener.
- Shows the target gesture and manages the game timer and score.
- Checks whether the player's gesture matches the target, and requires 50 confirmations before accepting a match.

### Architecture
```
Camera ──> OpenCV ──> MediaPipe Gesture Recognizer ──(UDP :5005)──> Unity Game
           (capture)   (landmarks + classification)                  (gameplay, UI, scoring)
```

## How to Play
1. Start the game from the main menu.
2. A target hand gesture appears on the **left** side of the screen.
3. Make that gesture in front of your camera. The hand on the **right** shows the last gesture that was detected.
4. Match as many gestures as you can before the timer runs out.

## How to Run
### Prerequisites
- Python 3 with `opencv-python` and `mediapipe`
- Unity 6 (6000.5.6f1)
- A webcam

### 1. Start the gesture recognition
```bash
cd hand-python/src
python3 hand-python.py
```
This opens the camera feed and starts detecting hand gestures. Press `q` to quit.

### 2. Start the Unity game
While `hand-python.py` is running, open the `hand-unity` project in Unity and press Play. The Python script sends the recognized gestures to the game over UDP.

## Technologies
| Technology | Purpose |
|---|---|
| Python | Gesture recognition pipeline |
| OpenCV | Real-time camera capture and image processing |
| MediaPipe | Hand landmark tracking and gesture classification |
| Unity / C# | Game development, UI, and gameplay logic |
| UDP Sockets | Low-latency communication between Python and Unity |

## Project Structure
```
Sign-It/
├── hand-unity/
│   ├── Assets/
│   │   └── Scripts/
│   │       ├── GameManager.cs        # Game state, target selection, scoring
│   │       ├── GuideScript.cs        # Displays the target gesture
│   │       ├── MenuManager.cs        # Main menu navigation
│   │       ├── PlayerScript.cs       # Displays the player's detected gesture
│   │       ├── TimerScript.cs        # Countdown timer
│   │       └── UdpRecieverScript.cs  # Receives gestures from Python
│   ├── Packages/
│   └── ProjectSettings/
│
├── hand-python/
│   ├── model/
│   │   └── gesture_recognizer.task   # MediaPipe gesture model
│   └── src/
│       ├── hand-python.py            # Live gesture recognition + UDP sender
│       └── test/
│           ├── images.jpg
│           ├── server.py
│           └── still-image.py
│
├── signit.png
├── .gitignore
└── README.md
```

## What I Learned
- Building a real-time computer vision pipeline and tuning it for responsiveness.
- Connecting two separate runtimes (Python and C#/Unity) with network sockets.
- Designing input validation that turns noisy ML predictions into smooth, reliable gameplay.
