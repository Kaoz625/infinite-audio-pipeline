> **REPLIT AGENT — START BUILDING IMMEDIATELY**
> Read this entire file, then start on Task 1 right now. Do not ask questions. Do not wait for input. Build everything in the task list, commit each completed task with prefix `replit: `, and push to main. When all tasks are done, run the project and verify it works.


# Infinite Audio Pipeline — Replit Agent Build Spec

Build from scratch. Commit with "replit: " prefix.

## Purpose
Generates speech, music, and sound effects infinitely. Feeds the video pipeline for audio tracks. Supports ElevenLabs TTS, Suno music, fal.ai audio, and local TTS fallback.

## Stack
- Python 3.11+, requests, python-dotenv, tqdm, anthropic

## Ethics
- Never clone real people's voices without consent
- Synthetic watermark in all output metadata
- No content involving minors

## Tasks

### 1. providers/elevenlabs_provider.py
```python
VOICES = {"narrator": "21m00Tcm4TlvDq8ikWAM", "female": "EXAVITQu4vr4xnSDxMaL", "male": "VR6AewLTigWG4xSOukaG"}
def generate_speech(text: str, voice="narrator", model="eleven_turbo_v2") -> str:
    """Returns path to output .mp3 file."""
```
Auth: `ELEVENLABS_API_KEY`. Use streaming endpoint for speed.

### 2. providers/fal_audio_provider.py
```python
MODELS = {
    "music": "fal-ai/stable-audio",
    "speech": "fal-ai/kokoro-tts",
    "fx": "fal-ai/stable-audio",
}
def generate(prompt: str, model="music", duration=30) -> str:
    """Returns path to output audio file."""
```
Auth: `FAL_KEY`.

### 3. providers/local_tts_provider.py
Fallback using `pyttsx3` (no API key needed):
```python
def generate_speech(text: str, rate=150, voice_index=0) -> str:
    """Uses system TTS engine. Returns .wav path."""
```

### 4. providers/suno_provider.py
Suno API (unofficial) for music generation:
- POST to `https://studio-api.suno.ai/api/generate/v2/`
- Auth: `SUNO_COOKIE` env var (session cookie)
- `generate_music(prompt: str, style="pop|hip-hop|ambient", instrumental=True) -> str`

### 5. script_writer.py
Uses Claude to write voiceover scripts from prompts:
```python
def write_script(topic: str, duration_seconds=30, tone="professional|casual|dramatic") -> str:
    """Returns a script optimized for TTS at ~150 words/minute."""
```

### 6. pipeline.py infinite loop
Read from `queue/pending.jsonl` → write script → generate audio → save to `outputs/` → log

### 7. main.py CLI
```
python main.py speak --text "Hello NYC" --provider elevenlabs
python main.py music --prompt "lo-fi hip hop beats" --duration 60
python main.py script --topic "NYC Tailblazers brand" --duration 30
python main.py infinite --delay 10
```

### 8. requirements.txt
```
anthropic>=0.39.0
requests>=2.31.0
python-dotenv>=1.0.0
pyttsx3>=2.90
tqdm>=4.66.0
fal-client>=0.5.0
```

### 9. .env.example
```
ANTHROPIC_API_KEY=
ELEVENLABS_API_KEY=
FAL_KEY=
SUNO_COOKIE=
```