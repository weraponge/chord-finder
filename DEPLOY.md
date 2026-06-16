# Chord Finder — Deployment Guide

Complete guide to deploy the Chord Finder app from scratch. The app consists of:

- **Frontend** — Static site (HTML/CSS/JS) hosted on Vercel
- **Backend** — FastAPI + BTC model hosted on Hugging Face Spaces (Docker)

---

## Architecture

```
┌─────────────────────────┐         ┌─────────────────────────────┐
│   Vercel (Frontend)     │  POST   │  HF Spaces (Backend)        │
│                         │────────▶│                             │
│  Static HTML/CSS/JS     │ /analyze│  FastAPI + BTC Model        │
│  deploy-rose-eta-38     │◀────────│  weraponge-fvapps.hf.space  │
│  .vercel.app            │  JSON   │  Docker SDK, port 7860      │
└─────────────────────────┘         └─────────────────────────────┘
```

---

## Prerequisites

- [Node.js](https://nodejs.org/) (for `npx vercel`)
- [Git](https://git-scm.com/)
- A [Vercel](https://vercel.com/) account
- A [Hugging Face](https://huggingface.co/) account with a write token

---

## 1. Backend Deployment (Hugging Face Spaces)

### 1.1 Create a Docker Space

```bash
# Install huggingface_hub CLI (optional, can also create via web UI)
pip install huggingface_hub

# Login
huggingface-cli login

# Create a new Space with Docker SDK
huggingface-cli repo create fvapps --type space --space-sdk docker
```

Or create via https://huggingface.co/new-space:
- SDK: **Docker**
- Visibility: Public (required for free tier)

### 1.2 Clone the Space repo

```bash
git clone https://huggingface.co/spaces/<YOUR_USERNAME>/fvapps /tmp/fvapps
cd /tmp/fvapps
```

### 1.3 Add backend files

The backend requires 4 files:

**`requirements.txt`**
```
fastapi==0.115.0
uvicorn[standard]==0.30.0
librosa==0.10.2
numpy<2
scipy
torch>=2.0.0
torchaudio>=2.0.0
pydantic>=2.0
python-multipart
pyyaml>=3.13
mir_eval>=0.5
httpx>=0.27.0
```

**`Dockerfile`**
```dockerfile
FROM python:3.11-slim

# System deps
RUN apt-get update && \
    apt-get install -y --no-install-recommends ffmpeg libsndfile1 git && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Install Python deps (cached layer)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Clone BTC model repo and download pre-trained weights
RUN git clone --depth 1 https://github.com/jayg996/BTC-ISMIR19.git /app/btc-repo

# Copy app code
COPY . .

EXPOSE 7860

CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "7860"]
```

**`app.py`** — FastAPI application (see `chord-service-v2/app.py`)

**`postprocess.py`** — Chord post-processing utilities (see `chord-service-v2/postprocess.py`)

### 1.4 Push to Hugging Face

```bash
cd /tmp/fvapps
git add app.py postprocess.py requirements.txt Dockerfile
git commit -m "Add chord detection backend"
git push origin main
```

If authentication is needed:
```bash
git remote set-url origin https://<USERNAME>:<HF_TOKEN>@huggingface.co/spaces/<USERNAME>/fvapps
git push origin main
```

### 1.5 Verify

Wait 5-10 minutes for the Docker image to build (first time). Check:

```bash
curl https://<USERNAME>-fvapps.hf.space/health
# Expected: {"status":"ok","version":"3.0.1","model":"BTC-large-voca"}
```

---

## 2. Frontend Deployment (Vercel)

### 2.1 Prepare the frontend directory

```bash
mkdir -p deploy/{js,css,assets}
```

Copy these files into `deploy/`:
```
deploy/
├── chord-finder.html      # Main HTML page
├── favicon.ico
├── vercel.json            # Vercel routing config
├── js/
│   ├── chord-finder.js   # Main app logic
│   ├── chord-diagrams.js # Chord diagram renderer
│   └── chord-utils.js    # Utilities
├── css/
│   └── styles.min.css    # Minified styles
└── assets/
    ├── favicon.svg
    ├── favicon.png
    ├── favicon-192.png
    ├── favicon-512.png
    └── apple-touch-icon.png
```

### 2.2 Configure the API endpoint

In `js/chord-finder.js`, set the backend URL (line 11):

```javascript
const API_ENDPOINT = 'https://<USERNAME>-fvapps.hf.space/analyze';
```

### 2.3 Create vercel.json

```json
{
  "buildCommand": "",
  "outputDirectory": ".",
  "rewrites": [
    { "source": "/", "destination": "/chord-finder.html" }
  ]
}
```

### 2.4 Deploy to Vercel

```bash
cd deploy
npx vercel --prod
```

First time: follow the prompts to link/create a Vercel project.
Subsequent deploys: add `--yes` to skip prompts.

```bash
npx vercel --prod --yes
```

### 2.5 Verify

Visit the URL printed by Vercel (e.g., `https://deploy-rose-eta-38.vercel.app/`).
Upload an audio file and confirm chord detection works end-to-end.

---

## 3. Environment Variables (Optional)

### Backend (HF Space settings → Variables)

| Variable | Purpose |
|----------|---------|
| `YT_EXTRACT_URL` | URL to a yt-dlp extraction microservice |
| `YT_EXTRACT_API_KEY` | API key for the extraction service |

These enable server-side YouTube audio extraction. Without them, YouTube support uses Piped API instances as fallback.

---

## 4. Updating

### Frontend changes
```bash
cd deploy
# Make edits...
npx vercel --prod --yes
```

### Backend changes
```bash
cd /tmp/fvapps
# Make edits...
git add -A && git commit -m "description" && git push origin main
```
The Space rebuilds automatically on push.

---

## 5. Troubleshooting

| Issue | Solution |
|-------|----------|
| Backend 404 on `/` | Ensure `app.py` has a `@app.get("/")` root endpoint |
| CORS errors | Check `CORSMiddleware` in `app.py` allows `"*"` or your frontend domain |
| Space stuck on "Building" | Check build logs on HF Space page; common issue is PyTorch download timeout — retry |
| HF 404 page (not FastAPI 404) | Space is still initializing; wait 1-2 minutes after build completes |
| Frontend shows old version | Vercel may cache; use `vercel --prod --force` |

---

## Live URLs

| Component | URL |
|-----------|-----|
| Frontend | https://deploy-rose-eta-38.vercel.app/ |
| Backend | https://weraponge-fvapps.hf.space |
| Backend Health | https://weraponge-fvapps.hf.space/health |
| HF Space Repo | https://huggingface.co/spaces/weraponge/fvapps |
