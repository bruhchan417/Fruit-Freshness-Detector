# 🍑 Fruit Freshness Detector 🥝

A web-based computer vision application built with **Streamlit** and **TensorFlow** that classifies the freshness of fruits using a pre-trained TensorFlow `SavedModel`. It supports both **static photo capture** and **real-time webcam detection** directly in the browser.

## ✨ Features

* **10-Class Freshness Classification**: Identifies whether **Apples, Oranges, Strawberries, Mangoes, and Bananas** are **Fresh** or **Rotten**.
* **Two Acquisition Modes**:
  * **📸 Snapshot Mode**: Capture a static image via your browser camera to view the bounding box, top prediction, confidence score, and a full probability breakdown table.
  * **📹 Live WebCam Mode**: Real-time video inference powered by `streamlit-webrtc`, supporting both front (`user`) and rear (`environment`) cameras on mobile and desktop devices.
* **Interactive Sidebar Controls**:
  * Configure custom `SavedModel` directory paths.
  * Load labels from disk (`labels.txt`) or upload a custom labels file.
  * Adjust the center-crop region size (`128` to `1024` pixels).
  * Configure WebRTC STUN/TURN relay settings.
* **Deployment & DevContainer Ready**: Pre-configured for CPU-safe TensorFlow execution, Python 3.11 runtime, and GitHub Codespaces.

## 🍎 Supported Classes

Defined in `labels.txt`:
* Fresh / Rotten **Apple**
* Fresh / Rotten **Orange**
* Fresh / Rotten **Strawberry**
* Fresh / Rotten **Mango**
* Fresh / Rotten **Banana**

## 🛠️ Tech Stack

* **Frontend / App Framework**: Streamlit (`streamlit`, `streamlit-webrtc`)
* **Machine Learning**: TensorFlow 2.14 (`SavedModel`), Keras, NumPy
* **Computer Vision & Media**: OpenCV (`opencv-python-headless`), Pillow, PyAV (`av`), `aiortc`
* **Data Display**: Pandas

## 📂 Project Structure

```text
.
├── .devcontainer/
│   └── devcontainer.json   # GitHub Codespaces / VS Code Dev Container config
├── model.savedmodel/       # Pre-trained TensorFlow SavedModel (224x224 input)
│   ├── saved_model.pb
│   └── variables/
├── app.py                  # Main Streamlit application
├── labels.txt              # Class labels corresponding to model outputs
├── requirements.txt        # Python dependencies
└── runtime.txt             # Python runtime version (3.11)
```

## 🚀 Getting Started

### Prerequisites

* Python **3.11** (recommended for `tensorflow==2.14.0` and `av` wheel compatibility)

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repository-url>
   cd <your-repository-folder>
   ```

2. **Create and activate a virtual environment**
   ```bash
   python3.11 -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the application**
   ```bash
   streamlit run app.py
   ```

The app will open in your browser at `http://localhost:8501`.

## 🌐 WebRTC Configuration (Optional)

By default, Live WebCam mode falls back to Google's public STUN server (`stun:stun.l.google.com:19302`). If deploying behind strict firewalls or NATs, configure custom STUN/TURN servers in `.streamlit/secrets.toml`:

```toml
[ice]
servers = [
  { urls = ["stun:stun.l.google.com:19302"] },
  { urls = ["turn:turn.example.com:3478"], username = "your_username", credential = "your_password" }
]
```

You can also enable **Force relay (TURN only)** from the sidebar once a TURN server is configured.

## ⚙️ Environment Variables (Optional)

| Variable | Default | Description |
| :--- | :--- | :--- |
| `MODEL_DIR` | `model.savedmodel` | Path to the folder containing `saved_model.pb` |
| `LABELS_PATH` | `labels.txt` | Path to the default class labels file |
