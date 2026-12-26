# 🚦 CrossGuard AI
### Predictive Road Safety Through Computer Vision
**Road Safety Innovation Challenge 2027**

> **Predict Danger. Protect Lives.**

CrossGuard AI is an AI-powered predictive road safety monitoring system designed to identify potentially dangerous interactions between pedestrians, two-wheelers and other vehicles before they result in collisions.

Using computer vision, multi-object tracking, trajectory analysis and collision-risk estimation, CrossGuard AI transforms conventional road surveillance into proactive road safety intelligence.

---

## 1. Project Overview

Road accidents involving pedestrians and two-wheeler riders remain a major road safety concern in India.

Traditional CCTV surveillance systems primarily record and monitor traffic activities. However, they generally do not provide predictive analysis of potentially dangerous interactions between road users.

CrossGuard AI addresses this problem through an intelligent monitoring system that:

- Detects pedestrians, motorcycles and other vehicles.
- Tracks individual road users across video frames.
- Analyses movement, speed and direction.
- Predicts short-term movement trajectories.
- Identifies potential path conflicts.
- Estimates collision-related risk using TTC and CPA.
- Generates visual and audio warnings.
- Records near-miss events for further analysis.

**Selected Challenge Theme:** Protecting Two-Wheeler Riders and Pedestrians.

---

## 2. Problem Statement

Pedestrians and two-wheeler riders are among the most vulnerable road users in India.

At pedestrian crossings, intersections and busy roads, dangerous interactions can occur when vehicles and pedestrians approach the same space without sufficient warning.

Existing surveillance systems largely focus on recording incidents rather than identifying potentially dangerous interactions in advance.

There is a need for an affordable, computer-vision-based solution that can analyse road-user movement and provide early warnings about potential collision risks.

CrossGuard AI aims to address this gap through predictive road safety intelligence.

---

## 3. Proposed Solution

CrossGuard AI uses CCTV cameras, webcams or uploaded road videos as input.

The system processes video frames using OpenCV and YOLO-based object detection. ByteTrack is used to maintain object identities across frames.

The movement analysis module estimates the positions, speeds and trajectories of detected road users.

A collision-risk prediction engine analyses potential path conflicts using:

- Time-to-Collision (TTC).
- Closest Point of Approach (CPA).
- Relative speed.
- Distance and predicted separation.
- Trajectory intersection.
- Detection confidence.

Based on configurable thresholds, interactions are classified into:

| Risk Level | System Response |
|---|---|
| Low | Continue monitoring |
| Medium | Generate caution indication |
| High | Trigger configured visual/audio warning |

Potential near-miss events are recorded and made available through the monitoring dashboard.

---

## 4. Key Features

### 4.1 AI Object Detection
- Detects pedestrians.
- Detects motorcycles and other vehicles.
- Uses YOLO-based computer vision.
- Displays bounding boxes and confidence scores.

### 4.2 Multi-Object Tracking
- Uses ByteTrack.
- Assigns tracking IDs.
- Maintains object movement history.
- Generates trajectory trails.

### 4.3 Movement Analysis
- Estimates movement direction.
- Analyses object positions.
- Estimates speed when camera calibration permits.
- Identifies pedestrian and vehicle movement zones.

### 4.4 Predictive Collision Risk Engine
- Analyses predicted trajectories.
- Calculates TTC where the motion assumptions are valid.
- Estimates CPA and predicted separation.
- Identifies potential path conflicts.
- Generates explainable risk classifications.

### 4.5 Intelligent Alert System
- Visual warnings.
- Audio alerts.
- Configurable risk thresholds.
- Event acknowledgement.
- Near-miss event logging.

### 4.6 Safety Analytics Dashboard
- Live road monitoring.
- Object detection statistics.
- Risk distribution.
- Event history.
- Near-miss analytics.
- Camera-wise risk analysis.
- Road risk hotspot visualization.

### 4.7 Camera and Road Zone Management
- CCTV and webcam configuration.
- Video upload.
- Road crossing configuration.
- Vehicle approach lane configuration.
- Conflict-zone definition.
- Camera calibration settings.

---

## 5. System Architecture

The system follows a modular architecture.

```text
             VIDEO INPUT
                   |
        CCTV / Webcam / MP4
                   |
                   v
          OPENCV PROCESSING
           Frame Extraction
                   |
                   v
          YOLO OBJECT DETECTION
                   |
                   v
          BYTETRACK TRACKING
                   |
          Object IDs and History
                   |
                   v
          MOVEMENT ANALYSIS
          Camera Calibration
          Speed Estimation
          Trajectory Prediction
                   |
                   v
        COLLISION RISK ENGINE
            TTC / CPA
          Relative Speed
         Path Conflict Analysis
                   |
                   v
          RISK CLASSIFICATION
                   |
          LOW / MEDIUM / HIGH
                   |
                   v
            ALERT SYSTEM
          Visual / Audio Alert
          Near-Miss Event Logging
                   |
                   v
              FASTAPI
          REST API / WebSocket
                   |
             MONGODB
                   |
                   v
           REACT DASHBOARD
          Live Monitoring
          Risk Analytics
          Event History
          Hotspot Visualization
```

---

## 6. Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Computer Vision | OpenCV |
| Object Detection | YOLO |
| Object Tracking | ByteTrack |
| Numerical Processing | NumPy |
| Backend | FastAPI |
| API Communication | REST API |
| Real-time Communication | WebSockets |
| Database | MongoDB |
| Frontend | React.js |
| Build Tool | Vite |
| Styling | Tailwind CSS |
| Charts | Recharts |
| Map Visualization | Leaflet |
| Icons | Lucide React |
| Version Control | Git and GitHub |

---

## 7. Project Structure

Recommended repository structure:

```text
CrossGuard-AI/
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── config.py
│   │   │
│   │   ├── routes/
│   │   │   ├── camera.py
│   │   │   ├── video.py
│   │   │   ├── events.py
│   │   │   ├── analytics.py
│   │   │   └── settings.py
│   │   │
│   │   ├── services/
│   │   │   ├── detection.py
│   │   │   ├── tracking.py
│   │   │   ├── movement.py
│   │   │   ├── prediction.py
│   │   │   └── alert.py
│   │   │
│   │   ├── models/
│   │   ├── database/
│   │   └── utils/
│   │
│   ├── requirements.txt
│   └── .env.example
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── hooks/
│   │   ├── assets/
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── package.json
│   └── .env.example
│
├── models/
│   └── README.md
│
├── sample_videos/
│
├── outputs/
│
├── docs/
│   ├── architecture.png
│   └── screenshots/
│
├── tests/
│
├── .gitignore
├── LICENSE
└── README.md
```

*This is the recommended structure; update it to match the actual repository before submission.*

---

## 8. System Workflow

### Step 1: Video Input
The system receives road footage through:
- CCTV streams.
- Webcam.
- Uploaded video files.

### Step 2: Frame Processing
OpenCV extracts frames and prepares them for object detection.

### Step 3: Object Detection
YOLO identifies pedestrians, motorcycles, cars and other supported road-user classes.

### Step 4: Object Tracking
ByteTrack assigns persistent tracking IDs and maintains movement history.

### Step 5: Movement Analysis
The system estimates object movement, direction and short-term trajectories.

### Step 6: Collision Risk Prediction
The prediction engine analyses potential path conflicts using TTC, CPA and relative movement.

### Step 7: Risk Classification
The interaction is classified into Low, Medium or High risk based on configurable thresholds.

### Step 8: Alert Generation
Visual and audio warnings are generated for configured risk conditions.

### Step 9: Event Storage
Near-miss events and relevant risk information are stored in MongoDB.

### Step 10: Dashboard Visualization
The React dashboard displays monitoring information, warnings, event history and analytics.

---

## 9. Installation and Setup

### Prerequisites

Install the following:

- Python 3.10 or compatible supported version.
- Node.js and npm.
- MongoDB.
- Git.
- A webcam or sample road video.

A GPU is optional; CPU inference can be used for initial testing, although processing may be slower.

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/CrossGuard-AI.git

cd CrossGuard-AI
```

### Step 2: Backend Setup

Create a virtual environment:

```bash
python -m venv venv
```

Activate it.

Windows:

```bash
venv\Scripts\activate
```

Linux/macOS:

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r backend/requirements.txt
```

### Step 3: Configure Environment Variables

Create a `.env` file using `.env.example`.

Example:

```env
MONGODB_URI=mongodb://localhost:27017
DATABASE_NAME=crossguard_ai

MODEL_PATH=models/best.pt

FRONTEND_URL=http://localhost:5173
```

Update the model path to the actual downloaded or trained model.

Do not commit credentials or private configuration files.

### Step 4: Start the Backend

```bash
cd backend

uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Backend:

```text
http://localhost:8000
```

API documentation:

```text
http://localhost:8000/docs
```

### Step 5: Frontend Setup

Open another terminal:

```bash
cd frontend

npm install
```

Create the frontend `.env` file:

```env
VITE_API_URL=http://localhost:8000
```

Start the application:

```bash
npm run dev
```

Frontend:

```text
http://localhost:5173
```

### Step 6: Database Setup

Start MongoDB locally or configure a MongoDB connection.

Create or use the database:

```text
crossguard_ai
```

Suggested collections:

```text
cameras
events
detections
alerts
analytics
settings
users
```

---

## 10. API Endpoints

The following endpoints describe the planned backend interface. Implemented routes may differ.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /api/camera/status | Camera status |
| POST | /api/video/upload | Upload road video |
| POST | /api/camera/start | Start monitoring |
| POST | /api/camera/stop | Stop monitoring |
| GET | /api/detections/latest | Latest detections |
| GET | /api/risks/current | Current risk information |
| GET | /api/events | Retrieve risk events |
| GET | /api/analytics/summary | Analytics summary |
| GET | /api/analytics/trends | Risk trends |
| GET | /api/hotspots | Risk hotspot information |
| PUT | /api/settings/risk | Update risk configuration |

WebSocket endpoint:

```text
/ws/monitoring/{camera_id}
```

Used for real-time monitoring updates when implemented.

---

## 11. Collision Risk Analysis

CrossGuard AI uses movement-related indicators to estimate potential collision risk.

### Time-to-Collision (TTC)

TTC estimates the time remaining before a collision under a defined motion model.

For simple one-dimensional closing motion:

\[
TTC = \frac{d}{v_{closing}}
\]

Where:

- d = current separation distance.
- v_closing = positive relative closing speed.

TTC is not meaningful when the objects are not on a collision course or are moving apart.

### Closest Point of Approach (CPA)

CPA estimates the minimum predicted separation between two moving objects under a constant-velocity assumption.

It helps identify whether two predicted paths may pass dangerously close to each other.

### Risk Classification

The risk engine combines:
- Predicted path intersection.
- TTC.
- CPA.
- Relative speed.
- Detection confidence.
- Configured conflict zones.

The resulting risk classification is configurable and must be validated against labelled test scenarios.

**Important:** Accurate real-world speed and distance estimation requires suitable camera calibration. Pixel movement alone should not be presented as real-world speed.

---

## 12. Testing and Evaluation

The system should be tested using different road scenarios.

| Test Scenario | Expected Behaviour |
|---|---|
| Pedestrian walking safely | Detect and track |
| Motorcycle approaching | Detect and track |
| Pedestrian entering vehicle path | Analyse potential conflict |
| Two road users moving apart | Avoid unnecessary collision warning |
| Stationary pedestrian | Track without assuming a collision |
| Multiple vehicles | Maintain individual tracking IDs |
| Partial object occlusion | Evaluate tracking continuity |
| Low-light footage | Evaluate detection reliability |
| Rainy conditions | Evaluate model limitations |

### Evaluation Metrics

Report actual measured results for:

- Object detection precision.
- Object detection recall.
- Tracking identity switches.
- Risk-event precision and recall.
- False alerts per hour.
- Warning lead time.
- Processing FPS.
- End-to-end alert latency.

Do not report unmeasured accuracy or accident-reduction percentages.

---

## 13. Privacy and Safety

CrossGuard AI is designed with responsible monitoring principles.

- No facial recognition is required.
- Use anonymised tracking IDs.
- Restrict access to recorded footage.
- Implement secure API access.
- Apply appropriate video-retention policies.
- Protect camera stream credentials.
- Include camera connection monitoring.
- Treat predictions as advisory warnings.
- Maintain human oversight during deployment.

The system does not control vehicles or guarantee accident prevention.

---

## 14. Expected Impact

CrossGuard AI aims to contribute to safer Indian roads by:

1. Identifying potentially dangerous pedestrian–vehicle interactions.
2. Providing earlier warnings for emerging road conflicts.
3. Improving awareness around pedestrian crossings.
4. Recording near-miss events.
5. Identifying recurring risk patterns.
6. Supporting data-driven road safety interventions.

The solution is intended to support traffic authorities and road safety teams.

Its effectiveness in reducing crashes must be established through controlled field evaluation.

---

## 15. Future Enhancements

- Edge AI deployment using NVIDIA Jetson.
- Integration with roadside warning displays.
- Night-time and low-light detection improvements.
- Rain-resistant computer vision models.
- Advanced trajectory prediction.
- Multiple CCTV camera integration.
- GPS-linked road-risk analytics.
- Integration with emergency response infrastructure where appropriate.
- Advanced road safety heatmaps.
- Field trials at pedestrian crossings and accident-prone intersections.

---

## 16. Limitations

The system's performance depends on:
- Camera placement and viewing angle.
- Video resolution and frame rate.
- Lighting and weather conditions.
- Object occlusion.
- Camera calibration.
- Detection and tracking reliability.
- Accuracy of motion assumptions.

The prototype is intended for demonstration and evaluation. It is not a certified traffic enforcement or autonomous vehicle control system.

---

## 17. Demo Video

**Project Demonstration:** [Insert demo video link]

The demonstration showcases:

1. Road video input.
2. Pedestrian and motorcycle detection.
3. Multi-object tracking.
4. Movement and trajectory analysis.
5. Potential collision-risk prediction.
6. Visual and audio warnings.
7. Event recording.
8. Safety analytics dashboard.

---

## 18. Project Information

**Project Name:** CrossGuard AI

**Challenge:** Road Safety Innovation Challenge 2027

**Selected Theme:** Protecting Two-Wheeler Riders and Pedestrians

**Domain:** Artificial Intelligence | Computer Vision | Road Safety

**Core Technologies:** Python, YOLO, OpenCV, ByteTrack, FastAPI, MongoDB and React.

**Repository:** [Insert GitHub repository link]

**Team:** [Insert team name and member details]

---

## 19. Acknowledgements

We acknowledge the developers and maintainers of the open-source libraries, frameworks, computer vision models and tools used in this project.

All datasets, pretrained models, libraries and external resources used in the final implementation should be credited in this section.

---

### CrossGuard AI

**Predict Danger. Protect Lives.**

*Building safer roads for every pedestrian and two-wheeler rider.*

Road Safety Innovation Challenge 2027
