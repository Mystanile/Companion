# Companion

> **[Octavian](https://github.com/Mystanile/octavian-agent) is the updated and better version of this project.** Companion was my first try at a desktop assistant.

A voice assistant for Windows. Hold a key and say what you want, for example "Make a folder called Lab 3 in my documents and open it." It does the task and answers out loud.

Python, PyQt6, Groq (Whisper and Llama 3.3 70B) and Edge TTS.

## How it works

1. You hold the backtick key (`` ` ``) and talk.
2. Whisper turns the recording into text.
3. Llama picks from 13 tools that open, read, create, edit, move, copy or delete files, or open a web page.
4. The tools run on your computer, and Edge TTS reads the answer aloud.

## Design decisions

- **The model never touches the disk.** It can only ask for one of the 13 tools. There is no tool that runs commands.
- **Every file path is checked in code, not in the prompt.** The path is resolved first, so `..` cannot lead out of the folders you allowed.
- **Errors go back to the model.** If a tool fails, the model sees why and can try another way. It gets six rounds per request, so it cannot loop forever.
- **You hold a key to talk.** The microphone is off the rest of the time.
- **Speech and the model run on Groq.** The computer does not need a strong graphics card, but the app needs the internet.

## Run it

**Before you start, set `allowed_roots` in `config.yaml` to a test folder.** The default is your whole home folder, deleting is permanent, and there is no confirmation box.

You need Windows 10 or 11, Python 3.10 or newer, a microphone and a free [Groq API key](https://console.groq.com).

```powershell
git clone https://github.com/Mystanile/Companion.git
cd Companion
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env      # then put your Groq key in .env
python main.py
```

`build.ps1` makes an `.exe`. The hotkey, voice and models are in `config.yaml`.

## Limits

Windows only, and there are no automated tests. Your voice and any file the assistant reads go to Groq. The answers go to Microsoft's speech service.
