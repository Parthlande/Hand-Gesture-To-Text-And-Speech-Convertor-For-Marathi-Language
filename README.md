# 🤟 Real-Time Sign to Text and Speech Converter for Marathi Language

## 📌 Project Overview

The **Real-Time Sign to Text and Speech Converter for Marathi Language** is an AI-powered assistive communication system designed to bridge the communication gap between hearing-impaired individuals and the general public.

The system uses Computer Vision and Deep Learning to recognize hand gestures in real time and convert them into meaningful Marathi text and speech.

Unlike traditional systems that recognize gestures letter by letter, this project focuses on word-level gesture recognition to make communication faster and more natural.

## 🎯 Objectives

- Recognize Marathi sign language gestures in real time.
- Convert recognized hand gestures into Marathi text.
- Generate Marathi speech from recognized text.
- Provide an affordable and user-friendly communication solution.
- Improve accessibility for hearing-impaired individuals.

## ✨ Key Features

- **Real-Time Gesture Recognition:** Captures hand gestures through a webcam.
- **Hand Landmark Detection:** Extracts 21 hand landmarks using MediaPipe.
- **Deep Learning-Based Recognition:** Uses CNN and LSTM-based techniques for gesture classification and temporal analysis.
- **Marathi Text Conversion:** Converts recognized gestures into Marathi (Devanagari) text.
- **Text-to-Speech:** Generates Marathi audio output.
- **Word-Level Recognition:** Recognizes predefined words instead of individual alphabets.
- **User-Friendly Interface:** Provides an intuitive way to interact with the system.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| OpenCV | Real-time video processing |
| MediaPipe | Hand detection and landmark extraction |
| TensorFlow / Keras | Deep learning model development |
| CNN | Spatial feature extraction |
| LSTM | Temporal sequence learning |
| NumPy | Numerical computations |
| gTTS / pyttsx3 | Text-to-Speech conversion |

## ⚙️ System Architecture

The system follows a sequential processing pipeline:

1. **Video Acquisition:** Captures live video through a webcam.
2. **Hand Detection:** Detects the hand using MediaPipe.
3. **Landmark Extraction:** Extracts 21 key points from the detected hand.
4. **Feature Processing:** Normalizes landmark coordinates and generates feature vectors.
5. **Gesture Recognition:** Processes gesture features using the CNN-LSTM model.
6. **Text Generation:** Maps recognized gestures to corresponding Marathi words or phrases.
7. **Speech Generation:** Converts Marathi text into speech using a Text-to-Speech engine.

## 🔄 Project Workflow

```text
       Webcam Input
             |
             v
       Video Capture
             |
             v
      Hand Detection
        (MediaPipe)
             |
             v
    Extract 21 Landmarks
             |
             v
    Feature Normalization
             |
             v
       CNN + LSTM
             |
             v
     Gesture Recognition
             |
             v
      Marathi Text
             |
             v
      Text-to-Speech
             |
             v
      Marathi Audio
```

## 💻 Hardware Requirements

- Processor: Intel i5 or equivalent (recommended).
- RAM: Minimum 8 GB (16 GB recommended).
- Storage: Minimum 256 GB.
- Webcam: Integrated or external webcam.
- GPU: Optional, recommended for faster model processing.

## 📦 Installation and Setup

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
```

### 2. Navigate to the Project Directory

```bash
cd <PROJECT_FOLDER>
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

If a `requirements.txt` file is available:

```bash
pip install -r requirements.txt
```

Otherwise, install the required libraries according to the versions used in the project:

```bash
pip install opencv-python mediapipe tensorflow numpy gTTS pyttsx3
```

### 5. Run the Project

Run the main Python application file:

```bash
python <main_file_name>.py
```

*Note: Replace the placeholder with the actual entry-point filename in your repository. The trained model and required dataset must also be available in their expected project directories.*

## ⚠️ Limitations

- Recognition is limited to predefined gestures.
- Accuracy may decrease under poor lighting conditions.
- Hand occlusion and incorrect positioning can affect recognition.
- Performance depends on the quality and diversity of training data.
- Real-time performance depends on system hardware.

## 🚀 Future Enhancements

- Expand the gesture vocabulary.
- Support complete sign language sentences.
- Improve recognition accuracy using advanced deep learning models.
- Develop a mobile application.
- Extend support to additional languages such as Hindi and English.

## 👨‍💻 Project Team

| Name | PRN |
|---|---|
| Kshitij Jadhao |  
| Parth Lande |  
| Ninad Kuralkar |  
| Ashish Pal |  

**Project Guide:** Prof. Sunita Chavan

**Department:** Information Technology  
**College:** Trinity Academy of Engineering, Pune  
**Academic Year:** 2025–2026

## 🎓 Acknowledgement

We sincerely thank our project guide, Prof. Sunita Chavan, and the Department of Information Technology, Trinity Academy of Engineering, Pune, for their valuable guidance and support throughout this project.

---

⭐ If you find this project interesting, consider giving the repository a star!
