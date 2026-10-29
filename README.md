# SmartCut — RYHATHON PS-05

AI video editing web app. Neraiya recordings upload pannunga, brief kudunga, app ungalukku:
- pauses, filler ("um"), repeat aana statements cut pannum (meaning maaraama, complete take-a vachukum)
- rendu camera-la same moment irundha kandupudikum (multi-camera duplicate)
- captions (SRT) automatic-a podum, "wrong => right" vachu names correct pannum
- background music podum, pesumbodhu music automatic-a kammi aagum (ducking)
- audio level ellam same-a aakkum (loudnorm)
- 3 versions: 16:9 presentation, 9:16 Reels, 30s teaser. **Ellame oru project.json-la irundhu**
- Oru edit pannina captions, music, ella versions-um update aagum
- Ovvoru clip-ayum ▶ click panna original recording + timestamp kaatum (provenance)
- Warnings: context miss, low-confidence caption, visual illa, duplicate, event order maaridichu

## Install (oru thadava mattum)
1. Python 3.10+ install pannunga
2. FFmpeg install pannunga (Windows: https://www.gyan.dev/ffmpeg/builds/ → extract → `bin` folder-a PATH-la add pannunga)
   Check: `ffmpeg -version`
3. Indha folder-la:
   ```
   pip install -r requirements.txt
   ```

## Run
- Windows: `run_windows.bat` double-click
- Mac/Linux: `./run.sh`

Browser-la open pannunga: **http://localhost:8000**

First time "Analyse" panna Whisper model (~140MB) download aagum, internet venum.

## Use panradhu
1. Recordings upload → (optional) music upload
2. Brief type pannunga → "Analyse & build rough cut"
3. Timeline-la: ✕ cut, ↺ restore, ↑↓ order maathu, text-a click panni caption correct pannu, ▶ original paaru
4. Versions → Render → play / mp4 / srt download
5. `project.json` download = editable project

## Optional
- AI (Gemini) story selection: `GEMINI_API_KEY` environment variable set pannunga. Illana smart rules vachu work aagum.
- Better accuracy: `WHISPER_MODEL=small` (slow-a irukum). Default `base`.

## Files
- `app/pipeline.py`: transcribe, analyse, warnings, captions, render (FFmpeg)
- `app/main.py`: API (FastAPI)
- `app/static/index.html`: web UI
- `workspace/`: uploads, project.json, rendered videos (auto create aagum)

## Demo tip
5–10 min chinna videos use pannunga. Pesumbodhu oru line-a rendu thadava sollunga, konjam pause vidunga, appo dhaan repeat/pause removal demo-la theriyum.
