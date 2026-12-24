# Companion

A voice assistant for Windows. Hold a key, say what you want, and it opens, moves or edits your files and answers out loud.

> "Make a folder called Lab 3 in my documents and open it."

It is about 1,000 lines of Python.

## How it works

1. You hold the backtick key (`` ` ``) and talk. A small orb in the corner of the screen shows that it is listening.
2. Whisper, running on Groq, turns the recording into text.
3. Llama 3.3 70B picks from 13 tools: open a file or web page, list, read, create, edit, rename, move, copy or delete. It can use several in a row, up to six rounds per request.
4. The tools run on your computer, and Edge TTS reads the answer aloud.

## Keeping the AI in its place

The model never touches the disk itself. It can only ask for a tool, and every file tool checks the path first.

- The path is resolved completely, so `..` can't be used to climb out.
- It has to be inside a folder listed under `allowed_roots` in `config.yaml`. Otherwise the tool refuses.

**Know this before you run it:** the default allowed folder is your whole home folder, and deleting is permanent. The model is told to delete only when you clearly ask, but no confirmation box appears. Set `allowed_roots` to a test folder first.

## Run it

You need Windows 10 or 11, Python 3.10 or newer, a microphone, and a free [Groq API key](https://console.groq.com).

```powershell
git clone https://github.com/Mystanile/Companion.git
cd Companion
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
```

Put your key in `.env`, then start it:

```powershell
python main.py
```

`build.ps1` packs it into an `.exe`, and `install_startup.ps1` starts that when you sign in.

## Settings

Everything is in `config.yaml`: the key you hold, the size and place of the orb, the models, the voice and the allowed folders.

## Where things are

| Path | What is in it |
|---|---|
| `main.py` | Start, hotkey and tray icon |
| `companion/agent.py` | The conversation with the model |
| `companion/tools.py` | The 13 tools |
| `companion/paths.py` | The path check |
| `companion/voice.py` | Recording, speech to text, text to speech |
| `companion/overlay.py` | The orb |

## Limits

- Windows only. Opening files uses a Windows function.
- Your voice and requests go to Groq, and the answers go to Microsoft's speech service. It does not work offline.
- There are no automated tests yet. The path check is the first thing that should get them.

## Built with

Python, PyQt6, Groq (Whisper and Llama 3.3 70B) and Edge TTS.
