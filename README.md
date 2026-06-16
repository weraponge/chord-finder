# 🎵 Chord Finder

AI-powered chord detection from audio files. Upload any song and get chords instantly.

**Live:** https://deploy-rose-eta-38.vercel.app/

## Features

- Upload audio files (MP3, WAV, M4A, OGG, FLAC) up to 30 MB
- AI chord recognition using BTC (Bi-directional Transformer for Chords)
- Real-time playback with synchronized chord highlighting
- Transpose chords to any key
- Grid and timeline view modes
- Print-friendly chord sheets
- Mobile responsive

## Architecture

| Component | Stack | Hosting |
|-----------|-------|---------|
| Frontend | Static HTML/CSS/JS | [Vercel](https://vercel.com) |
| Backend | FastAPI + PyTorch + BTC Model | [Hugging Face Spaces](https://huggingface.co/spaces/weraponge/fvapps) (Docker) |

## Project Structure

```
chord-finder/
├── deploy/                  # Frontend (deployed to Vercel)
│   ├── chord-finder.html    # Main page
│   ├── vercel.json          # Routing config
│   ├── js/
│   │   ├── chord-finder.js  # Core app logic + API calls
│   │   ├── chord-diagrams.js
│   │   └── chord-utils.js
│   ├── css/styles.min.css
│   └── assets/              # Favicons
├── chord-service-v2/        # Backend source
│   ├── app.py               # FastAPI server
│   ├── postprocess.py       # Chord smoothing/filtering
│   ├── Dockerfile
│   └── requirements.txt
├── DEPLOY.md                # Full deployment guide
└── README.md
```

## Quick Start

### Deploy Backend (Hugging Face Spaces)

```bash
# Create a Docker Space on huggingface.co, then:
git clone https://huggingface.co/spaces/<user>/fvapps
cp chord-service-v2/{app.py,postprocess.py,requirements.txt,Dockerfile} fvapps/
cd fvapps && git add -A && git commit -m "Deploy" && git push
```

### Deploy Frontend (Vercel)

```bash
# Update API_ENDPOINT in deploy/js/chord-finder.js to your Space URL
cd deploy
npx vercel --prod
```

See [DEPLOY.md](DEPLOY.md) for the complete step-by-step guide.

## API

```
POST https://weraponge-fvapps.hf.space/analyze
Content-Type: multipart/form-data

Body: file=<audio_file>

Response: {
  "chords": [{"time": 0.0, "duration": 1.5, "chord": "C"}...],
  "duration": 180.5,
  "bpm": 120
}
```

## Credits

- [BTC-ISMIR19](https://github.com/jayg996/BTC-ISMIR19) — Chord recognition model
- [librosa](https://librosa.org/) — Audio processing
- [FastAPI](https://fastapi.tiangolo.com/) — Backend framework

## License

MIT
