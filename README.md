# Real-Time Hand Gesture Recognition with ESP32

A computer vision prototype that classifies hand gestures from a webcam and includes ESP32 firmware for controlling an LED through serial commands. The project explores how machine learning and embedded systems can support touchless device control.

## Features

- Live webcam capture and hand landmark visualization.
- Single-hand tracking using MediaPipe.
- Binary gesture classification using a saved Keras model.
- Five-prediction majority voting to reduce fluctuations in the displayed result.
- ESP32 LED control through serial commands.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Python | Computer vision and inference |
| OpenCV | Video capture and visualization |
| MediaPipe | Hand tracking and landmark extraction |
| NumPy | Feature preparation and prediction aggregation |
| TensorFlow / Keras | Loading and running the trained model |
| Arduino C++ / ESP32 | Serial command handling and LED control |

## How It Works

```mermaid
flowchart TD
    A[Webcam] --> B[MediaPipe hand tracking]
    B --> C[Extract x, y, z landmark coordinates]
    C --> D[Keras model inference]
    D --> E[Binary classification]
    E --> F[Five-prediction majority vote]
    F --> G[Display stable prediction]
    H[Serial command from host] --> I[ESP32 firmware]
    I --> J[LED on GPIO 5]
    F -. Proposed serial integration .-> H
```

The Python script converts webcam frames to RGB, extracts the detected hand's landmark coordinates, and passes them to `gesture_model.h5`. A prediction above 0.5 is classified as 1; otherwise it is classified as 0. The most recent five predictions are aggregated before the stable result is displayed. The ESP32 firmware independently responds to serial characters `1` and `0` to switch its LED output on and off.

## Repository Structure

```text
Gesture-recognition/
├── model (1).py               # Real-time gesture inference
├── gesture_model.h5           # Saved Keras model
├── connection.ino             # Serial LED control sketch
├── esp32code.ino              # ESP32 LED control sketch
├── Project_Working_Steps (1).docx
└── module diagram.png
```

## Getting Started

### Prerequisites

- Python environment compatible with TensorFlow and MediaPipe's Hands API
- Webcam
- Arduino IDE with ESP32 board support (for the hardware demonstration)
- ESP32 and a suitable LED circuit on GPIO 5 (with a current-limiting resistor if using an external LED)

### 1. Clone the repository

```bash
git clone https://github.com/SakthiGobika/Gesture-recognition.git
cd Gesture-recognition
```

### 2. Install Python dependencies

```bash
python -m pip install opencv-python mediapipe numpy tensorflow
```

The repository does not include a pinned dependency manifest. Use compatible library versions if the installed MediaPipe package does not provide `mp.solutions.hands` or if model loading fails.

### 3. Run gesture recognition

```bash
python "model (1).py"
```

Keep `gesture_model.h5` in the working directory. Position one hand in front of the webcam and observe the stable binary prediction. Press `q` to exit.

### 4. Test the ESP32 firmware independently

Open either LED-control sketch as a separate Arduino sketch, select the ESP32 board and serial port, and upload it. Open Serial Monitor at 9600 baud. Send `1` to turn on the output and `0` to turn it off. Verify the GPIO 5 wiring for your board.

## Current Limitations

- The Python script displays the predicted class but does not transmit it to the ESP32. Automatic gesture-to-LED control requires a serial integration step.
- The gesture-to-class mapping and training procedure are not defined in the reviewed source code.
- No model accuracy benchmark or pinned dependency versions are included in the reviewed repository files.

## Future Enhancements

- Connect Python inference to the ESP32 using a serial interface.
- Document gesture classes, training data, and evaluation metrics.
- Handle failed webcam reads and serial disconnections gracefully.
- Add configurable gesture-to-device actions and a reproducible dependency file.
