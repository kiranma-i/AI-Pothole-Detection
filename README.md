# 🛣️ AI-Pothole-Detection

An AI-powered road infrastructure inspection and pothole detection system built using **Python, YOLOv8, OpenCV and Streamlit**.

The application processes road images and dashcam videos to detect potholes, filter vehicles, track road defects across consecutive video frames, estimate damage severity and generate downloadable inspection reports.

---

## 🎯 Project Objective

To automate road damage inspection using computer vision and provide actionable insights that can support road maintenance planning and infrastructure monitoring.

---

## ✨ Key Features

- **Image and Video Analysis:** Supports JPG, JPEG, PNG, MP4, AVI and MOV files.
- **AI-Powered Detection:** Uses YOLOv8 and OpenCV for road damage detection.
- **Vehicle Filtering:** Masks detected vehicles to reduce false pothole detections.
- **Unique Pothole Tracking:** Uses centroid-based tracking to reduce duplicate counting across consecutive video frames.
- **Severity Classification:** Categorizes detected potholes based on their relative image area.
- **Interactive Dashboard:** Displays detection counts, severity distribution, estimated patching area and visual analytics.
- **Automated Reporting:** Generates downloadable PDF inspection reports, CSV logs and annotated videos.
- **Session Management:** Allows users to download results without resetting the dashboard.

---

## 🚦 Severity Classification

| Severity | Relative Area | Suggested Priority |
|---|---|---|
| 🔴 High | ≥ 3.8% | High-priority inspection |
| 🟡 Medium | 1.2% to < 3.8% | Routine maintenance assessment |
| 🟢 Low | < 1.2% | Routine monitoring |

**Note:** Severity classification is based on image-area heuristics. It does not directly measure pothole depth or physical structural damage.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python 3.10+ |
| Deep Learning | YOLOv8, Ultralytics |
| Computer Vision | OpenCV |
| Data Processing | NumPy, Pandas |
| User Interface | Streamlit |
| Visualization | Altair, Pillow |
| Report Generation | FPDF2 |
| Version Control | Git, GitHub |

---

## ⚙️ System Workflow

1. Upload a road image or video.
2. Process the uploaded media.
3. Apply object detection and vehicle filtering.
4. Identify potential potholes.
5. Track unique defects across video frames.
6. Estimate severity using relative area.
7. Display detection results and visual analytics.
8. Generate downloadable inspection reports.

---

## 📂 Project Structure

```
AI-Pothole-Detection/
├── app.py
├── detector.py
├── report_generator.py
├── requirements.txt
├── .gitignore
└── README.md
```

| File | Description |
|---|---|
| app.py | Streamlit application and interactive dashboard |
| detector.py | Detection, vehicle filtering and centroid tracking |
| report_generator.py | PDF report and CSV log generation |
| requirements.txt | Project dependencies |
| .gitignore | Excludes unnecessary and sensitive files |
| README.md | Project documentation |

---

## 🚀 Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/kiranma-i/AI-Pothole-Detection.git
cd AI-Pothole-Detection
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the application

```bash
python -m streamlit run app.py
```

### 4. Open the application

Open the local Streamlit URL displayed in your terminal.

```
http://localhost:8501
```

**Note:** Base YOLOv8 weights may download automatically during the first execution. Standard YOLOv8 weights do not include a dedicated pothole class; direct pothole detection requires suitable custom-trained weights or an additional detection method.

---

## 🌍 Real-World Applications

- Smart city infrastructure monitoring
- Automated road condition inspection
- Highway maintenance planning
- Municipal road damage assessment
- Dashcam-based road monitoring
- Transportation infrastructure analytics

---

## 📊 Limitations

- Detection performance depends on image quality, lighting and road conditions.
- Centroid-based tracking may produce duplicate or missed detections.
- Physical area estimates require appropriate camera calibration or scale references.
- Severity estimates should not replace professional engineering inspections.

---

## 🔮 Future Enhancements

- Custom-trained pothole detection model
- GPS-based pothole location mapping
