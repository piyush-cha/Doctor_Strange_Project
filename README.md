# Doctor Strange Magic Circles

> A Python computer vision project that overlays spinning Doctor Strange magic circles onto your hands when you make a wide palm gesture!

## Overview
This project uses **OpenCV** and Google's **MediaPipe** library to track your hand movements in real-time using your webcam. It calculates the distance between the joints in your hand to determine if your palm is open or closed.
- If your hand is slightly open, it draws geometric connecting lines across your palm.
- If your palm is completely open, it calculating a diameter based on the size of your hand, and overlays two spinning magical shields directly on top of your palm. 
- It also plays an ambient background track (`bgm.mp3`) using `pygame` while the animation is running.

## Prerequisites
Before you run this project, make sure you have the following installed on your system:
- **Python 3.9+** (It is recommended to run this project in a virtual environment)
- A working webcam attached to your computer.

## Setup & Installation

**1. Clone the repository**
```bash
git clone https://github.com/piyush-cha/Doctor_Strange_Project.git
cd Doctor_Strange_Project
```

**2. Create a virtual environment**
```bash
python -m venv .venv
```

**3. Activate the virtual environment**
- **Windows:**
  ```powershell
  .\.venv\Scripts\activate
  ```
- **macOS / Linux:**
  ```bash
  source .venv/bin/activate
  ```

**4. Install project dependencies**
```bash
python -m pip install -r requirements.txt
```

*(Note: If `requirements.txt` is missing, you can install the dependencies directly using: `pip install opencv-python mediapipe pygame`)*

## Running the Project
Once your virtual environment is activated and the dependencies are installed, you can start the program by running:

```bash
python main.py
```

### Controls
To stop the program, close the camera window, and stop the music, press the **`q`** key on your keyboard while the video window is active.

## Troubleshooting
- **No music playing or `pygame` error?** Make sure you ran `pip install pygame` and that the `bgm.mp3` file is located in the same directory as `main.py`.
- **Camera not opening?** Ensure no other applications (like Zoom or Teams) are currently using your webcam. If you have multiple cameras, you may need to change `cv2.VideoCapture(0)` on line 11 to `cv2.VideoCapture(1)` or similar.
- **Hand not being detected?** Make sure the `hand_landmarker.task` file is present in the main directory.
