# Jarvis — Desktop Voice Assistant

**A Windows desktop assistant with an Eel web UI, wake-word detection, face authentication, app/website launching, WhatsApp and Android control, and Gemini chat.**

![Python](https://img.shields.io/badge/python-3.10-3776AB?logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/platform-Windows-0078D4?logo=windows&logoColor=white)
![UI](https://img.shields.io/badge/UI-Eel%20%2B%20HTML%2FJS-2ea44f)

> This repository is a fork of [projectswithdigambar/jarvis](https://github.com/projectswithdigambar/jarvis). The documentation below describes the code as it exists in this fork, including its Windows-specific assumptions and the manual setup steps the code expects.

Jarvis is a local desktop assistant. A Python backend exposes functions to an HTML/CSS/JS interface through [Eel](https://github.com/python-eel/Eel), while speech recognition, text-to-speech, OpenCV face auth, and Android automation run natively on the machine.

## Features

- **Voice or typed commands** through the Eel UI
- **Wake-word listener** using Porcupine (`jarvis` / `alexa`) that triggers `Win + J`
- **Face authentication** with OpenCV LBPH before the assistant unlocks
- **Launch desktop apps and websites** stored in SQLite command tables
- **Play a song on YouTube** by voice command
- **WhatsApp** message, call, and video-call deep links
- **Android phone calls and SMS** through `adb`
- **Contact book and personal details** managed from the UI
- **Gemini chat** for anything that is not a built-in command
- **Custom assistant name** shown in the interface

## Requirements

- **Windows 10/11** — the code uses `sapi5`, `os.startfile`, `start msedge.exe`, `shutdown`, and `adb` commands
- **Python 3.10** recommended (the pinned OpenCV/NumPy versions target it; newer Pythons may need updated pins)
- **Microsoft Edge** (the launcher opens the UI with `msedge.exe`)
- **A microphone and webcam** for voice commands and face auth
- **ADB** on `PATH` for the Android/phone features
- **A Gemini API key** if you want chat responses

## Setup

### 1. Clone and create a virtual environment

```bash
git clone https://github.com/subhranshu28-tech/jarvis.git
cd jarvis
python -m venv .venv
.venv\Scripts\activate
```

### 2. Install dependencies

`requirements.txt` is stored as **UTF-16LE**, which some `pip` versions cannot read directly. Convert it first:

```bash
# Git Bash / WSL / macOS
iconv -f UTF-16LE -t UTF-8 requirements.txt > requirements.utf8.txt
pip install -r requirements.utf8.txt
```

On Windows without `iconv`, open `requirements.txt` in Notepad and save it as UTF-8, then run `pip install -r requirements.txt`.

Install PyAudio separately if its wheel is not available for your Python version:

```bash
pip install pyaudio
```

### 3. Create the SQLite database

The app opens `jarvis.db` in the repository root, but the table-creation code in `engine/db.py` is commented out. Save the following as `init_db.py` in the repository root:

```python
import sqlite3

con = sqlite3.connect("jarvis.db")
con.executescript("""
CREATE TABLE IF NOT EXISTS sys_command (
  id INTEGER PRIMARY KEY, name VARCHAR(100), path VARCHAR(1000)
);
CREATE TABLE IF NOT EXISTS web_command (
  id INTEGER PRIMARY KEY, name VARCHAR(100), url VARCHAR(1000)
);
CREATE TABLE IF NOT EXISTS contacts (
  id INTEGER PRIMARY KEY, name VARCHAR(200), mobile_no VARCHAR(255),
  email VARCHAR(255), address VARCHAR(255)
);
CREATE TABLE IF NOT EXISTS info (
  name VARCHAR(100), designation VARCHAR(50), mobileno VARCHAR(40),
  email VARCHAR(200), city VARCHAR(300)
);
""")
con.commit()
con.close()
print("Created jarvis.db")
```

Then run it once:

```bash
python init_db.py
```

You can then add commands and contacts through the UI, or insert rows directly.

### 4. Configure the Gemini key

Edit `engine/config.py`:

```python
ASSISTANT_NAME = "jarvis"
LLM_KEY = "your-gemini-api-key"
```

Leave `LLM_KEY` empty if you only need the built-in commands; chat requests will print an error instead of answering.

### 5. Prepare the Android connection (optional)

`device.bat` enables ADB over Wi-Fi and also contains a hard-coded fallback IP (`192.0.0.4`). Edit that value to match your phone, then run the script from a terminal with the phone connected over USB once.

## Run

Always run from the repository root — `www/`, `engine\...`, and `jarvis.db` are resolved relative to it.

```bash
# UI + wake-word listener (two processes)
python run.py

# UI only
python main.py
```

The launcher opens Edge in app mode at `http://localhost:8000/index.html`. Complete face authentication, then speak or type a command.

## Example commands

| Command | Action |
| --- | --- |
| `open notepad` | Launch an app from `sys_command` |
| `open youtube` | Open a URL from `web_command` |
| `play <song> on youtube` | Play the first YouTube result |
| `send message to <contact>` | Choose WhatsApp or mobile, then compose |
| `phone call to <contact>` | Call through WhatsApp or `adb` |
| `video call to <contact>` | Start a WhatsApp video call |
| anything else | Sent to Gemini |

## Project layout

```
jarvis/
├── main.py                 # Eel app, face-auth gate, Edge launcher
├── run.py                  # Starts the UI and the hotword listener
├── device.bat              # ADB-over-Wi-Fi helper (edit the IP)
├── requirements.txt        # Pinned dependencies (UTF-16)
├── engine/
│   ├── command.py          # Speech I/O and command dispatch
│   ├── features.py         # Apps, YouTube, WhatsApp, ADB, Gemini, UI APIs
│   ├── helper.py           # YouTube parsing, ADB helpers, markdown cleanup
│   ├── config.py           # Assistant name and Gemini key
│   ├── db.py               # SQLite notes/schema (mostly commented out)
│   └── auth/               # OpenCV face recognition + trained model
└── www/                    # Eel frontend (HTML/CSS/JS, audio, images)
```

## How it works

1. `run.py` starts the Eel app and a Porcupine wake-word process.
2. Saying “Jarvis” or “Alexa” sends `Win + J`, which focuses the app.
3. The UI calls `allCommands`, which either records speech or accepts typed text.
4. The command dispatcher matches built-ins first; everything else goes to Gemini.
5. Responses are spoken with `pyttsx3` and mirrored into the UI.

## Notes and limitations

- **Windows-only** in practice. The speech engine, app launching, Edge launcher, face-auth camera backend, and shutdown commands all assume Windows.
- **Not a packaged app.** You need Python, Edge, a microphone, and (for phone features) ADB installed.
- **The database is not seeded.** App/website/contact commands fail until the tables exist and contain rows.
- **Phone automation is coordinate-based.** `sendMessage` taps fixed screen positions, so it only works on the Android device and SMS layout it was recorded against.
- **Face auth is single-person.** `engine/auth/recoganize.py` maps the trained model to a hard-coded name; retrain it for your own face.
- **No automated tests.** The project is a local automation demo rather than a hardened product.
- **Secrets live in source.** Keep `LLM_KEY` out of commits if you customize it.

## Attribution

Forked from [projectswithdigambar/jarvis](https://github.com/projectswithdigambar/jarvis). Refer to the upstream repository for its original authorship and licensing.
