# Friday Assistant — Edge MVP (Offline)

Short description

This repository is an **offline edge MVP** for a face-activated voice controller on Windows.

Quick start (Windows):

1. Install Python 3.10+.
2. Open PowerShell and run:
   ```powershell
   cd "C:\Users\sr552\OneDrive\Documents\Friday_Assistant"
   ./run.ps1
   ```

## Running the Full Assistant

1. **Enroll your face** (One time):
   ```powershell
   .\venv\Scripts\python.exe enroll.py
   ```
   Press **'s'** when your face is visible to save your profile.

2. **Start the Assistant**:
   ```powershell
   ./start.ps1
   ```

Notes
- The code uses fallbacks when optional packages are missing (MediaPipe/OpenCV/VOSK). For a production system follow the architecture doc and deploy on managed infrastructure.

Files
- `enroll.py` — capture & store a face embedding using MediaPipe FaceMesh (or Haar cascade fallback)
- `face_voice_control.py` — main loop: camera-based face detection with temporal smoothing, liveness checks, activation → command handling
- `commands.py` — mapping from recognized text to OS actions
- `system_ops.py` — helper functions for OS interaction (open files, run commands)
- `dry_run.py` — simple simulation to verify scaffold
- `run.ps1` — helper script to create venv and run the demo
- `start.ps1` — script to launch the main assistant

Privacy: all face embeddings are stored locally in `data/` by default. Remove that file for full reset.
