# AgeWell — Resume Bullet Points

Pick the bullet points that best fit your target role. Tailor the metrics/wording as needed.

---

## Full-Stack / Software Engineering

- Built **AgeWell**, a full-stack Alzheimer's care platform using **React 18 + Vite**, **Node.js/Express**, and **MongoDB**, enabling real-time caregiver monitoring and patient-independence features across a dual-dashboard interface
- Designed and implemented a **RESTful Express API** that aggregates MongoDB event logs via pipeline queries, serving health checklists, activity feeds, and daily medical summaries to React clients
- Integrated **Leaflet + Leaflet Routing Machine** to deliver a real-time, turn-by-turn GPS navigation experience with voice guidance (Web Speech API) and visual directional cues for Alzheimer's patients
- Developed a one-touch **emergency alert system** using the browser Geolocation API and **Twilio SMS**, instantly notifying caregivers with the patient's live coordinates
- Engineered seamless **Python–Node.js interoperability**: Express spawns Python child processes on demand, with MongoDB acting as the shared event bus between the two runtimes

---

## Computer Vision / AI/ML

- Built a **real-time dual-model computer vision pipeline** in Python combining **YOLOv8n** (object detection) and **MediaPipe Pose** (pose estimation) running concurrently at **20 FPS** on a **480×360** video stream, classifying 4 patient activity states: standing, consuming, walking, and fallen
- Engineered a **landmark-based fall-detection algorithm** tracking all **33 MediaPipe body landmarks** per frame; computed Euclidean distances between landmark pairs (head–foot > 150 px / ~42% of 360 px frame height = upright; below threshold = potential fall) and triggered Twilio SMS emergency alerts with a **5-second re-alert cooldown** to prevent duplicate notifications
- Designed a **multi-stage object classification pipeline** for pill/food/water discrimination using YOLOv8n at a **0.25 confidence threshold** — combining bounding-box geometry (area, aspect ratio), OCR keyword matching (**20+ medicine keyword patterns** including `mg`, `rx`, `capsule`, `prescription`), and pose-state context (e.g. "consuming" posture elevates pill-bottle priority)
- Implemented an **OCR caching system** (keyed by frame index + bounding-box coordinates) that flushes every **100 frames**, eliminating redundant Tesseract calls on unchanged detections and reducing per-frame processing overhead
- Applied systematic performance optimizations: **process every 5th frame** (skipping 80% of captured frames), **buffer size = 1** to minimize capture lag, and per-category detection cooldowns — **30 minutes** for food events, **30 seconds** for water events — preventing event log spam
- Tuned MediaPipe Pose at **model complexity 1**, **0.5 detection confidence**, and **0.5 tracking confidence**, tracking **33 skeletal landmarks** per person and computing joint angles (via `atan2`) to distinguish consuming gestures from standing posture
- Integrated **pyttsx3 text-to-speech** with speech rate of **150 WPM** and volume at **0.9** to provide real-time audible feedback to patients when object detections or pose changes are logged

---

## Data / Backend

- Designed a **MongoDB event-logging schema** (database: `Terrahacks2025`, collection: `logs`) capturing time-stamped health events across **6 event categories** (fallen, consuming, food, water, pill, pose) and built **Express.js REST API** exposing **6 endpoints** on port 5001: `/api/recent-events`, `/api/event-stats`, `/api/daily-summary`, `/api/checklist-data`, `/api/medical-summary`, and `/api/health`
- Built a **3-stage MongoDB aggregation pipeline** (`$match` → `$group` → `$sort`) to compute per-event counts, last-occurrence timestamps, and average occurrences per day across a configurable N-day window; results power the caregiver's live activity dashboard
- Implemented a **time-bucketed daily checklist system** that queries today's event log and maps events into **3 time windows** (morning 6–12h, afternoon 12–18h, evening 18–22h) × **3 health categories** (food, water, medication), producing a **9-item boolean checklist** refreshed on every API call
- Created a **cross-language medical summary pipeline**: the Express `/api/medical-summary` endpoint spawns a Python child process (`check.py`) on demand, which re-runs the MongoDB aggregation and returns a formatted plain-text health report consumed by the React `MedicalSummary` component
- Engineered an **event statistics endpoint** that computes `average_per_day = count / days` for any named event over a sliding time window, returning `first_occurrence`, `last_occurrence`, and total count — enabling caregivers to identify behavioral trends and anomalies
- Secured MongoDB Atlas connectivity using **TLS with CA certificate validation** (via `certifi`) and environment-variable secret management (`dotenv`) across both the Node.js and Python services

---

## Systems / DevOps

- Architected a **polyglot microservice system** integrating a React frontend, Express REST API, and Python computer-vision services, all sharing a MongoDB data layer — deployed and demoed live at **TerraHacks 2025**
- Managed cross-language dependencies across **Node.js (npm)** and **Python (pip/requirements.txt)**, with environment secrets handled securely via `dotenv`

---

## One-Liner Summary (for project section header)

> **AgeWell** | React · Node.js/Express · Python · MongoDB · YOLOv8 · MediaPipe · OpenCV · Twilio · Leaflet  
> *Full-stack Alzheimer's care platform with real-time computer vision fall/medication detection, GPS navigation, caregiver dashboards, and SMS emergency alerts — built at TerraHacks 2025.*
