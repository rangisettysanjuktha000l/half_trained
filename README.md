# BEAUTIFYAI 🌟

A deep learning-based face image beautification system using a **FIBGAN-inspired architecture**. Upload a face photo and instantly receive **Low / Medium / High** intensity beautified versions while preserving identity.

---

## Tech Stack

| Layer      | Technology                              |
|------------|-----------------------------------------|
| Frontend   | React 18 + TailwindCSS                  |
| Backend    | FastAPI (Python 3.11)                   |
| AI Engine  | OpenCV (GAN-simulation pipeline)        |
| Container  | Docker + Docker Compose                 |

---

## Project Structure

```
beautify_ai/
├── backend/
│   ├── main.py              # FastAPI app + beautification logic
│   ├── requirements.txt
│   ├── Dockerfile
│   └── uploads/             # temp upload dir (auto-created)
├── frontend/
│   ├── src/
│   │   ├── App.js
│   │   ├── index.css
│   │   └── components/
│   │       ├── UploadZone.jsx
│   │       ├── CompareSlider.jsx
│   │       ├── ResultCard.jsx
│   │       └── LoadingSpinner.jsx
│   ├── public/
│   ├── .env
│   ├── tailwind.config.js
│   ├── Dockerfile
│   └── nginx.conf
└── docker-compose.yml
```

---

## ▶ Run Locally (Recommended)

### 1 — Backend

```bash
cd backend

# Create a virtual environment (optional but recommended)
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Mac/Linux

pip install -r requirements.txt
python main.py
```

API will be live at: **http://localhost:8000**  
Interactive docs: **http://localhost:8000/docs**

---

### 2 — Frontend

```bash
cd frontend
npm install
npm start
```

App will open at: **http://localhost:3000**

---

## 🐳 Run with Docker Compose

```bash
# From the project root
docker compose up --build
```

| Service   | URL                        |
|-----------|----------------------------|
| Frontend  | http://localhost:3000       |
| Backend   | http://localhost:8000       |
| API Docs  | http://localhost:8000/docs  |

---

## API Endpoints

| Method | Endpoint   | Description                              |
|--------|------------|------------------------------------------|
| GET    | `/`        | Health check                             |
| GET    | `/health`  | Health check (JSON)                      |
| POST   | `/upload`  | Upload & validate an image               |
| POST   | `/beautify`| Process image → returns 4 base64 images  |

### `/beautify` Response

```json
{
  "original": "<base64_png>",
  "low":      "<base64_png>",
  "medium":   "<base64_png>",
  "high":     "<base64_png>"
}
```

---

## Beautification Pipeline

| Level  | Techniques Applied                                               |
|--------|------------------------------------------------------------------|
| Low    | Gaussian blur + Bilateral filter + Brightness boost              |
| Medium | Bilateral filter + YCrCb histogram equalisation + Unsharp mask   |
| High   | Double bilateral filter + HSV saturation + Soft glow + Warm tone |

---

## Features

- 🖼 Drag-and-drop image upload (JPG / PNG / WebP, max 10 MB)
- 🎚 Intensity slider (0–100) with Low / Medium / High presets
- ✨ AI beautification pipeline (3 outputs simultaneously)
- 🔀 Before/After comparison slider on every result card
- ⬇ Per-image download button
- 🌙 Dark AI-themed UI with glassmorphism &amp; gradient effects
- 📦 Docker-ready

---

## Environment Variables

| Variable              | Default                   | Description             |
|-----------------------|---------------------------|-------------------------|
| `REACT_APP_API_URL`   | `http://localhost:8000`   | Backend API base URL    |

Edit `frontend/.env` to change the backend URL before building.

---

## Roadmap — Real FIBGAN Integration

1. Replace OpenCV simulation with trained PyTorch GAN model
2. Add face detection &amp; alignment pre-processing (dlib / MediaPipe)
3. Identity-preserving loss using FaceNet embeddings
4. Model versioning &amp; A/B result comparison
5. Batch processing support

---

*Built with ❤ using FastAPI, React, OpenCV, and TailwindCSS.*
"# half-trained" 
"# half_trained" 
"# half_trained" 
