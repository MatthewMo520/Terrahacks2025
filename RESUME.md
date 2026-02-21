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

- Built a **real-time computer vision pipeline** in Python combining **YOLOv8 (object detection)** and **MediaPipe (pose estimation)** to classify patient activity states (standing, walking, falling, lying down) at up to 20 FPS
- Implemented an **OCR-based medication recognition system** using **Tesseract OCR** and **OpenCV** to identify pill bottles from a live camera feed, automatically logging medication events to MongoDB
- Optimized the CV pipeline with frame caching, FPS throttling, and detection cooldowns to minimize redundant computation and maintain low-latency real-time performance
- Leveraged **PyTorch + TorchVision** alongside YOLOv8 nano model weights for efficient on-device inference without requiring GPU hardware

---

## Data / Backend

- Designed a **MongoDB event-logging schema** capturing time-stamped health events (medication, food, water intake, pose changes) and built aggregation pipelines to compute daily statistics and usage patterns for caregiver dashboards
- Created a Python **daily health reporting module** (`check.py`) that queries MongoDB aggregations to generate human-readable medical summaries surfaced via the Express API

---

## Systems / DevOps

- Architected a **polyglot microservice system** integrating a React frontend, Express REST API, and Python computer-vision services, all sharing a MongoDB data layer — deployed and demoed live at **TerraHacks 2025**
- Managed cross-language dependencies across **Node.js (npm)** and **Python (pip/requirements.txt)**, with environment secrets handled securely via `dotenv`

---

## One-Liner Summary (for project section header)

> **AgeWell** | React · Node.js/Express · Python · MongoDB · YOLOv8 · MediaPipe · OpenCV · Twilio · Leaflet  
> *Full-stack Alzheimer's care platform with real-time computer vision fall/medication detection, GPS navigation, caregiver dashboards, and SMS emergency alerts — built at TerraHacks 2025.*
