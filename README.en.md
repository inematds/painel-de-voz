# Voice Panel

[![Voice Panel](guia/assets/banner-en.jpg)](https://inematds.github.io/painel-de-voz/guia/en/)

**[Português](README.md) · English · [Español](README.es.md)**

## What it is

Voice Panel is an interface for people who use or want to build a personal assistant like Intelecto. It brings together a microphone, editable text, conversation, and a holographic core that shows the assistant's state. In the demo, you can hear a briefing, a spoken summary with fictional data. To talk to your own assistant, install the local bridge, the program that connects the panel to the assistant on your computer. The idea came from Mark-LVII by FatihMakes.

[Open panel](https://inematds.github.io/painel-de-voz/app/) · [Guide](https://inematds.github.io/painel-de-voz/guia/en/) · [Plugin analysis](docs/ANALISE-MARK-LVII.md)

> Read this project's README and find out which assistant I already use. Explain how to connect Voice Panel to it and how to test local recording. Show what you plan to change and wait for my approval before modifying my system.

## How much it costs

The panel, the guide, and the demo are free. On your computer, transcription, voice, and conversation through Ollama run with no usage charges. You only spend if you ask your subscription AI for help or connect an assistant that charges: check the price on the official website.

- **🧠 AI:** Your subscription AI explains how to connect the panel and uses your plan's limit. The local AI transcribes your speech and handles the conversation through Ollama, with no plan used.
- **⚙️ Software, no AI:** The bridge, which connects the panel to the assistant, and the voice for the responses run on your computer, without using your subscription.
- **🔌 External service:** The project doesn't call any paid API. If you connect another assistant that uses an external service, any charges come from that service.

## What’s in the kit

This kit helps you talk to your personal assistant, correct what the microphone picked up, and follow on screen when it is listening, processing, and responding. Here’s what you get:

**The main pieces**

- **[Conversation panel](app/index.html)**: brings together the microphone, text, responses, and sound buttons on a single page, with the conversation from the open tab.
- **[Recording and continuous listening](app/capture.js)**: records requests of up to three minutes or, in continuous listening, ends the recording after about three seconds of silence.
- **[Five animated visuals](app/hologram.js)**: shows a robot, a robot woman, a 3D face, an audio wave, or a core, which change as the panel listens, processes, or speaks.
- **[Local bridge](bridge.py)**: connects the panel to the assistant on your computer; transcribes and speaks if you install the voice programs and models.
- **[Connection to Intelecto v2](adapters/intelecto.py)**: opens the conversation with Intelecto v2, downloaded separately, in simulated mode or with local AI, which runs on your computer.

**What's included**

- **[Sample adapter](adapters/briefing.py)**: reads a calendar and returns a text summary; works as a template for connecting another assistant to the panel.
- **[Sample calendar](adapters/agenda-exemplo.json)**: includes two fictional appointments so you can change the times and watch the summary change.
- **[Demo audio files](app/briefing.mp3)**: play a fictional summary and a ready-made response, in two Portuguese voices, without installing the bridge.
- **[Plugin ideas study (in Portuguese)](docs/ANALISE-MARK-LVII.md)**: explains seven ideas for assistant features, with a suggested test for each one, and includes a hands-on exercise.

---

## Technical installation

### Try the demo

The public page has a fictional narrated briefing, a Canvas hologram, and text submission in demo mode. Click **Ligar som** and then **Mostrar briefing de exemplo**. On the public site, **Gravar pergunta** checks whether the browser recognizes Portuguese on the device. If it offers the language, use **Baixar português para o microfone** and try again. Allow microphone access, speak, and click **Parar e transcrever**. If the feature is unavailable, use the local installation or type. The bridge below uses its own local recognition and lets you review the transcription before sending it.

### Connect the local bridge

Use [Python 3.10 or later](https://www.python.org/downloads/), [Git](https://git-scm.com/install/), and a current browser. Open a terminal (PowerShell on Windows, Terminal on macOS or Linux), go to the folder where you keep your projects, and paste the block below. On Windows, replace `python3` with `py -3` if needed.

```bash
git clone https://github.com/inematds/painel-de-voz.git
cd painel-de-voz
python3 bridge.py
```

Open `http://127.0.0.1:8765/app/`. The bar below the title should say “Local bridge · demo responses”. Type “Olá” and send it. In this mode, the bridge returns the text it received. To listen and transcribe locally, install `faster-whisper` and `piper-tts` in your Python environment and have a multilingual faster-whisper model and a Portuguese Piper voice on disk. The commands below install the packages and download the multilingual `base` model for transcription and the Brazilian Faber voice once. After that, the bridge reads the files from disk. Stop the previous bridge with Ctrl+C before starting the voice-enabled version.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install faster-whisper piper-tts
python -c "from faster_whisper.utils import download_model; download_model('base')"
python -m piper.download_voices pt_BR-faber-medium
python bridge.py --whisper-model base --piper-model pt_BR-faber-medium.onnx
```

If you already have the inemavox environment with faster-whisper, you can use that Python and the cached model, for example `--whisper-model base`. On Windows, create the environment with `py -3 -m venv .venv` and activate it with `.venv\Scripts\Activate.ps1`. Linux was used for testing.

## The process from start to finish

1. **Connect Intelecto v2**. With the bridge stopped, download Intelecto v2 next to the project. Use the line with the voice parameters if you downloaded the models above.

   ```bash
   git clone https://github.com/inematds/intelecto-v2.git ../intelecto-v2
   python3 bridge.py --intelecto ../intelecto-v2
   python3 bridge.py --intelecto ../intelecto-v2 --whisper-model base --piper-model pt_BR-faber-medium.onnx
   ```

   The command uses Intelecto's simulated engine. To talk to an AI model, open Ollama, run `ollama list` in another terminal, and copy a name from the `NAME` column. Stop the bridge with Ctrl+C and run the same line, adding `--intelecto-model LOCAL-MODEL-NAME` with the copied name in place of the placeholder. The conversation goes through Ollama at `127.0.0.1:11434`. The adapter keeps its own state in `~/.painel-de-voz/intelecto` and opens the conversation with an empty tool registry. Intelecto's direct memory can store requests such as “remember that…”.

2. **Try voice**. Open the local panel, click **Gravar pergunta**, allow microphone access, speak, and click **Parar e transcrever**. Review and send. With sound on, Piper reads the response in Portuguese. The bridge plays up to 3,000 characters per response.
   Enable “Enviar automaticamente após transcrever” to send the speech as soon as the text is ready. With this option off, you can review the text and click “Enviar”. In the Visual selector, choose Robô, Mulher-robô, or Rosto 3D. Rosto 3D is an illuminated human mesh that changes perspective as the head turns. The wave and core are also in the same selector. The wave shows the actual signal from the microphone and audio played by the panel. The core pulses with the audio. The avatars’ mouths move only when the assistant responds with audio played through the panel.

   In Rosto 3D, the response text suggests shapes for the lips, and the played audio guides their opening. The timing of the shapes to the speech is approximate.

   Choose the speaker in the Voz selector and click Ouvir amostra. The demo offers Faber and Edresson. In the local bridge, you’ll see the Piper voices you configured and the Portuguese voices installed in your browser.

   To make a long request, click Gravar pergunta and finish with Parar e transcrever. Each request can last up to three minutes. Short pauses won’t end a manual recording.

   To talk without pressing the button for every request, turn on Escuta contínua and automatic sending. After about three seconds of silence, the panel sends the request and starts listening again after responding. With automatic sending off, it waits for your review. Use Desligar escuta contínua to turn off the microphone.

   To offer two Piper voices, download Faber and Edresson and repeat the --piper-model option in the line that starts the bridge. See the example below.

   ```bash
   python -m piper.download_voices pt_BR-faber-medium pt_BR-edresson-low
   python bridge.py --whisper-model base --piper-model pt_BR-faber-medium.onnx --piper-model pt_BR-edresson-low.onnx
   ```

   [Piper · Faber](https://huggingface.co/rhasspy/piper-voices/tree/main/pt/pt_BR/faber) · [Piper · Edresson](https://huggingface.co/rhasspy/piper-voices/blob/main/pt/pt_BR/edresson/low/MODEL_CARD)

3. **Connect another assistant**. The `--adapter` option goes last and takes the executable and its fixed arguments. Each turn, the process receives JSON on stdin and returns JSON on stdout. Use stderr for diagnostics and treat `session` as an identifier for reusing the history. The bridge enforces an 85-second limit per turn.

   ```bash
   python3 bridge.py --adapter python3 adapters/briefing.py adapters/agenda-exemplo.json
   ```

   Ask “give me the agenda briefing.” Then change the time in `adapters/agenda-exemplo.json` and repeat. This is an example of an independent plugin that reads a file.

   | Input | Output |
   |---|---|
   | `{"session":"uuid","text":"me dê o briefing"}` | `{"reply":"Bom dia. Sua agenda tem dois compromissos."}` |

The adapter process runs with the permissions of the person who starts the bridge. Configure only an executable you already know. The public panel does not forward audio to the local service. The bridge accepts connections only on loopback and requires the local origin in requests. The panel measures audio from the briefing and responses played through the local bridge. Browser voice playback may work without the panel having access to the signal.

## Based on Mark-LVII

[Mark-LVII by FatihMakes](https://github.com/FatihMakes/Mark-LVII) is the source of inspiration and analysis. The panel was implemented separately. The [study of separable components](docs/ANALISE-MARK-LVII.md) covers briefings, routines, citation checking, resumable tasks, confirmations, and tips for connecting new adapters.
[MediaPipe canonical face model](https://github.com/google-ai-edge/mediapipe/blob/61827c737472301b00078c3a70bf0815c2964a33/mediapipe/modules/face_geometry/data/canonical_face_model.obj) · [Apache License 2.0](docs/LICENSE-MEDIAPIPE.txt)
