🤟 Sign Language Recognition System
  A real-time hand gesture recognition application that translates sign language gestures into text with voice output — built for accessibility and inclusive communication.


📌 Overview
  This desktop application uses computer vision to recognize hand gestures in real time via webcam and converts them into readable text with a built-in voice announcement feature. The system is designed to bridge communication gaps for individuals who use sign language.

✨ Features
  🖐️ Real-time Gesture Detection — Live webcam feed processed frame by frame
  🔊 Voice Output — Recognized gesture is spoken aloud using text-to-speech
  🕐 Live Clock & Date Display — Integrated real-time clock in the GUI
  🖥️ Desktop GUI — Clean Tkinter-based interface with gesture status display
  ⚡ Low Latency — Near-instant gesture recognition using MediaPipe landmarks


🎮 Recognized Gestures
Gesture                                   Meaning
✅ Thumb lowest, fingers ascending        Okay
👎 Fingers descending order               I dislike it
✌️ Index + middle fingers up              Victory / We Won!
🛑 Hand flat, fingers horizontal          STOP! Don't Move
☝️ Index finger pointing toward camera    Hey You!!

🧠 How It Works
  The system uses MediaPipe Hands to detect 21 hand landmarks in real time. Rather than training a deep learning model, it applies geometric rules based on relative finger landmark positions and 3D vector angle calculations to classify gestures:
  1.Webcam captures live video frames
  2.MediaPipe detects hand landmarks (21 key points)
  3.Finger tip coordinates are compared relationally (y-axis, x-axis, angles)
  4.Gesture label is determined and displayed on screen
  5.User can click "Sound" to hear the gesture spoken aloud


🛠️ Tech Stack
Computer Vision   : OpenCV (cv2), MediaPipe
GUI               : Tkinter, Pillow (PIL)
Text-to-Speech    : pyttsx3
Language          : Python

📁 Project Structure
sign-language-recognition/
│
├── sign_language_recognition.py    # Main application file
├── requirements.txt
└── README.md

⚙️ Installation & Setup
1. Clone the Repository
  bashgit clone https://github.com/NireekshaB/sign-language-recognition.git
  cd sign-language-recognition
2. Install Dependencies
  bashpip install -r requirements.txt
3. Requirements
  opencv-python
  mediapipe
  pyttsx3
  Pillow
4. Run the Application
  bashpython sign_language_recognition.py

Note: Make sure your webcam is connected and accessible before running.


🖥️ UI Overview
  Top bar — Application title
  Live clock — Updates every second
  Camera feed — Shows real-time webcam with hand landmarks drawn
  Current Gesture label — Displays detected gesture name
  Sound button — Speaks the current gesture aloud
  Exit button — Closes the application cleanly


🔮 Future Improvements
  Expand gesture vocabulary to cover full ASL/ISL alphabets
  Add CNN-based deep learning model for more complex gestures
  Support for two-hand gestures
  Mobile application version


📜 License
  This project was developed as part of academic coursework at PESITM, Shivamogga.

⭐ Star this repo if you find it helpful!
