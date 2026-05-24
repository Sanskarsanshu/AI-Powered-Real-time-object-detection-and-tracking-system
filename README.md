# AI Vision Tracker Pro

A **production-grade**, real-time object detection and tracking system built with **YOLOv8**, **ByteTrack**, **OpenCV**, and **Streamlit**. Features an enterprise-grade SOC dashboard with advanced analytics. Fully optimized for **Lightning AI** cloud deployment.

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![YOLOv8](https://img.shields.io/badge/YOLOv8-Ultralytics-purple)
![Streamlit](https://img.shields.io/badge/UI-Streamlit-red?logo=streamlit)
![Lightning AI](https://img.shields.io/badge/Cloud-Lightning%20AI-blueviolet)

---

## Features

### Core Detection & Tracking
| Feature | Description |
|---------|-------------|
| **Real-Time Detection** | YOLOv8 (Nano / Small / Medium) with GPU auto-detection |
| **Object Tracking** | ByteTrack assigns persistent unique IDs across frames |
| **Movement Trails** | Analytical trails visualize each object's movement path |
| **Speed Estimation** | Per-object speed badges (pixels/frame) |
| **Face Blur** | One-click privacy mode blurs detected faces |

### Advanced Analytics
| Feature | Description |
|---------|-------------|
| **Line-Crossing Counter** | Counts objects crossing a configurable line (IN / OUT) |
| **Zone Intrusion Detection** | Polygon-based restricted area monitoring |
| **Heatmap Overlay** | Density map showing where objects spend time |
| **Smart Alerts** | On-screen warnings when specific classes appear |
| **Live Charts** | Real-time bar charts and per-class breakdown tables |
| **Dwell Time Tracking** | Measures how long each object stays in the scene |

### Interface
| Feature | Description |
|---------|-------------|
| **Enterprise SOC Dashboard** | Professional dark theme with Inter typography |
| **Class Filtering** | Filter by group (People, Vehicles, Animals) or individual classes |
| **Recording** | Save annotated video output as MP4 |
| **Screenshots** | Capture the current annotated frame as JPEG |
| **Cloud Auto-Detection** | Automatically adapts UI for cloud environments |

---

## Project Structure

```
├── app.py                  # Streamlit web application (cloud-ready)
├── detector.py             # YOLOv8 detection engine
├── tracker.py              # Tracking manager (trails, counts, dwell time)
├── video_processor.py      # Video capture, FPS, recording, screenshots
├── utils/
│   ├── __init__.py
│   ├── config.py           # Colors, class groups, UI constants
│   ├── visualizer.py       # OpenCV rendering (boxes, HUD, heatmap)
│   └── analytics.py        # Zone detection, line crossing, speed, alerts
├── .streamlit/
│   └── config.toml         # Streamlit theme configuration
├── lightning.yaml           # Lightning AI deployment config
├── requirements.txt         # Python dependencies (headless OpenCV)
├── .gitignore
└── README.md
```

---

## Quick Start (Local)

### 1. Clone the Repository

```bash
git clone https://github.com/Sanskarsanshu/AI-Powered-Real-time-object-detection-and-tracking-system.git
cd AI-Powered-Real-time-object-detection-and-tracking-system
```

### 2. Create Virtual Environment

```bash
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch

```bash
streamlit run app.py
```

### 5. Start Detecting

1. Upload a **video file** (MP4, AVI, MOV, MKV, WebM) in the sidebar.
2. Choose the **YOLOv8 model size** (nano = fastest, medium = most accurate).
3. Enable desired features (trails, heatmap, line counter, zone intrusion, alerts).
4. Click **▶️ Start** and watch the real-time tracking.

---

## Deploy on Lightning AI

### Step 1: Create a Lightning AI Studio

1. Go to [lightning.ai](https://lightning.ai) and sign in.
2. Create a new **Studio** (select a GPU machine — T4 or L4 recommended).

### Step 2: Clone the Repository

```bash
git clone https://github.com/Sanskarsanshu/AI-Powered-Real-time-object-detection-and-tracking-system.git
cd AI-Powered-Real-time-object-detection-and-tracking-system
```

### Step 3: Install System Dependencies

```bash
sudo apt-get update && sudo apt-get install -y libgl1-mesa-glx libglib2.0-0 ffmpeg
```

### Step 4: Install Python Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Run the Application

```bash
streamlit run app.py --server.port 8000 --server.address 0.0.0.0 --server.headless true
```

The app will be available at the Lightning AI Studio URL on port `8000`.

> **Note:** The application automatically detects cloud environments and disables webcam access. Use the video upload feature instead.

---

## Model Comparison

| Model | Parameters | Speed | Accuracy | Use Case |
|-------|-----------|-------|----------|----------|
| `yolov8n` | 3.2 M | Fastest | Good | Real-time on CPU |
| `yolov8s` | 11.2 M | Fast | Better | Balanced performance |
| `yolov8m` | 25.9 M | Moderate | Best | High accuracy with GPU |

---

## Tech Stack

- **Detection:** Ultralytics YOLOv8
- **Tracking:** ByteTrack (built-in via Ultralytics)
- **Video Processing:** OpenCV (headless for cloud)
- **UI:** Streamlit
- **Compute:** PyTorch (CPU / CUDA auto-detection)
- **Analytics:** NumPy, Pandas
- **Cloud:** Lightning AI

---

## GPU Optimization

The application automatically detects CUDA-capable GPUs and runs inference on them. For best performance on Lightning AI:

- Use an **L4** or **A10G** machine for optimal price/performance
- The `yolov8n` model runs at **60+ FPS** on GPU
- The `yolov8m` model runs at **25+ FPS** on GPU

---

## License

This project is for educational and research purposes.
