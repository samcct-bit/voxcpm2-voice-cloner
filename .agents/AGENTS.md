# Project-Scoped Rules: VoxCPM2 Voice Cloner

Here are project-specific behaviors for Antigravity AI agents:

## 1. Running commands
- Always use the local virtual environment Python: `.\.venv\Scripts\python.exe`
- To generate cloned voice for user prompt: `.\.venv\Scripts\python.exe clone.py "<text>" --voice <name>`
- To list all voices: read directories under `voices/`
- To run WebUI: `.\.venv\Scripts\python.exe app.py`

## 2. Commit safety
- Do not automatically perform `git push`, `git commit` or `git pull` without user confirmation.
