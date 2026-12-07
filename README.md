# 🛡️ VulnPilot

A beginner-friendly security checker for systems you own.

> ⚠️ Scan only systems you own or have written permission to test.

## Features
- Checks for 3 missing security headers
- Runs as a Google ADK agent
- Needs no API key

## Quick start (Windows)
```powershell
git clone https://github.com/MAHESH-DALVI/vulnpilot.git
cd vulnpilot
python -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements.txt
```
Run `python target.py` in one terminal, then in another:
```powershell
.\.venv\Scripts\python run.py
```

## Roadmap
- [x] Header check
- [ ] Scope gate
- [ ] Cookie and TLS checks
- [ ] Report with fixes
