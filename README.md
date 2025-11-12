HandGestureAuth is a real-time authentication system that uses hand gesture recognition as a secure alternative to traditional passwords.
It captures and analyzes hand gestures using MediaPipe and OpenCV, enabling touchless user authentication through a webcam.

Features

Real-time hand detection using webcam

Gesture-based authentication (custom gestures supported)

Fast and accurate recognition with MediaPipe Hand Landmarks

Simple Python-based setup

Can be integrated into GUI or web-based login systems


HandGestureAuth/
│
├── gesture_auth_cli.py          # Command-line version
├── gesture_auth_gui.py          # Tkinter GUI version
├── gesture_auth.db              # SQLite database (auto-created)
├── README.md                    # This file
└── requirements.txt             # Python dependencies

pip install opencv-python mediapipe pillow #install the dependencies
