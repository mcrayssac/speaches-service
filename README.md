# Speaches Service

A containerized audio processing service providing Speech-to-Text (STT) and Text-to-Speech (TTS) capabilities via an OpenAI-compatible API. Built on [Speaches AI](https://github.com/speaches-ai/speaches) with CUDA GPU acceleration support.

## 📋 Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [API Reference](#api-reference)
- [Usage Examples](#usage-examples)
- [Models](#models)
- [Troubleshooting](#troubleshooting)

## ✨ Features

### Speech-to-Text (STT)
- **Audio Transcription**: Convert audio files to text in the original language
- **Audio Translation**: Translate audio from any supported language to English
- **Multiple Response Formats**: JSON, verbose JSON, text, SRT, VTT
- **Language Detection**: Automatic language detection or manual specification

### Text-to-Speech (TTS)
- **Speech Synthesis**: Convert text to natural-sounding audio
- **Multiple Voices**: Support for various voice profiles (e.g., `af_heart`, `ff_siwis`)
- **Multi-language Support**: English (en-us), French (fr-fr), and more
- **Adjustable Speed**: Control speech rate from 0.25x to 4.0x
- **Multiple Output Formats**: MP3, WAV, FLAC, OGG, OPUS

### Additional Features
- **Speech Timestamps**: Extract word-level timestamps from audio
- **OpenAI-Compatible API**: Drop-in replacement for OpenAI's audio API
- **GPU Acceleration**: CUDA support for fast inference on NVIDIA GPUs
- **API Key Authentication**: Optional Bearer token authentication
- **Model Caching**: Local HuggingFace cache for faster startup

## 🏗️ Architecture

```
speaches_service/
├── compose.yaml                           # Docker Compose configuration
├── .env                                   # Environment variables
├── K - Speaches - Audio.postman_collection.json  # API testing collection
├── cache/
│   └── hub/                               # HuggingFace model cache
│       ├── models--speaches-ai--Kokoro-82M-v1.0-ONNX/  # TTS model
│       └── models--Systran--faster-whisper-small/      # STT model
└── files/                                 # Sample audio files
    ├── audio_example.mp3
    └── response.mp3
```

## 📦 Prerequisites

- **Docker** with Docker Compose v2+
- **NVIDIA GPU** with CUDA support
- **NVIDIA Container Toolkit** (nvidia-docker2)
- Minimum **4GB VRAM** recommended

### Verify NVIDIA Docker Support

```bash
docker run --rm --gpus all nvidia/cuda:12.0-base nvidia-smi
```

## 🚀 Installation

### 1. Clone and Navigate

```bash
cd speaches_service
```

### 2. Configure Environment

Copy and customize the environment file:

```bash
cp .env.example .env
```

Edit `.env` with your preferred settings (see [Configuration](#configuration)).

### 3. Start the Service

```bash
docker compose up -d
```

### 4. Verify Deployment

```bash
# Check service health
curl http://localhost:8030/health

# List available models
curl http://localhost:8030/v1/models
```

## ⚙️ Configuration

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `SPEACHES_PORT` | `8030` | Host port mapping for the API |
| `API_KEY` | *(empty)* | API key for authentication (leave empty to disable) |
| `WHISPER_TTL` | `-1` | Model TTL in VRAM (-1 = keep loaded indefinitely) |
| `WHISPER_COMPUTE_TYPE` | `float16` | CUDA compute type (`float16`, `float32`, `int8`, `int8_float16`) |
| `WHISPER_DEVICE` | `cuda` | Inference device (`cuda` or `cpu`) |
| `UVICORN_WORKERS` | `1` | Number of API workers (higher = more VRAM usage) |
| `ENABLE_UI` | `false` | Enable Gradio web UI (API-only by default) |

### Example `.env` File

```env
# Speaches Service Environment Configuration
SPEACHES_PORT=8030
API_KEY=your-secret-api-key
WHISPER_TTL=-1
WHISPER_COMPUTE_TYPE=float16
WHISPER_DEVICE=cuda
UVICORN_WORKERS=1
```

## 📚 API Reference

### Base URL

```
http://localhost:8030/v1
```

### Authentication

If `API_KEY` is set, include the Bearer token in all requests:

```
Authorization: Bearer your-api-key
```

---

### List Models

**GET** `/v1/models`

Returns available STT and TTS models.

**Response:**
```json
{
  "data": [
    {"id": "Systran/faster-whisper-small", "object": "model"},
    {"id": "speaches-ai/Kokoro-82M-v1.0-ONNX", "object": "model"}
  ]
}
```

---

### Audio Transcription

**POST** `/v1/audio/transcriptions`

Transcribe audio to text in the original language.

**Request (multipart/form-data):**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `file` | file | Yes | Audio file (MP3, WAV, M4A, etc.) |
| `model` | string | Yes | Model ID (e.g., `Systran/faster-whisper-small`) |
| `response_format` | string | No | Output format: `json`, `verbose_json`, `text`, `srt`, `vtt` |
| `language` | string | No | ISO 639-1 language code (e.g., `en`, `fr`) |
| `temperature` | float | No | Sampling temperature (0-1) |

**cURL Example:**
```bash
curl -X POST "http://localhost:8030/v1/audio/transcriptions" \
  -H "Authorization: Bearer your-api-key" \
  -F "file=@audio.mp3" \
  -F "model=Systran/faster-whisper-small" \
  -F "response_format=verbose_json"
```

**Response (verbose_json):**
```json
{
  "text": "Hello, this is a transcription test.",
  "language": "en",
  "duration": 3.5,
  "segments": [
    {
      "start": 0.0,
      "end": 3.5,
      "text": "Hello, this is a transcription test."
    }
  ]
}
```

---

### Audio Translation

**POST** `/v1/audio/translations`

Translate audio from any language to English.

**Request (multipart/form-data):**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `file` | file | Yes | Audio file to translate |
| `model` | string | Yes | Model ID |
| `response_format` | string | No | Output format |

**cURL Example:**
```bash
curl -X POST "http://localhost:8030/v1/audio/translations" \
  -H "Authorization: Bearer your-api-key" \
  -F "file=@french_audio.mp3" \
  -F "model=Systran/faster-whisper-small"
```

---

### Text-to-Speech

**POST** `/v1/audio/speech`

Generate audio from text input.

**Request (application/json):**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `input` | string | Yes | Text to synthesize |
| `model` | string | Yes | TTS model ID |
| `voice` | string | Yes | Voice profile |
| `language` | string | No | Language code (e.g., `en-us`, `fr-fr`) |
| `response_format` | string | No | Output format: `mp3`, `wav`, `flac`, `ogg`, `opus` |
| `speed` | float | No | Speech speed (0.25 - 4.0, default: 1.0) |

**Available Voices:**
- `af_heart` - English (US) female
- `ff_siwis` - French female
- *(more voices available depending on model)*

**cURL Example (English):**
```bash
curl -X POST "http://localhost:8030/v1/audio/speech" \
  -H "Authorization: Bearer your-api-key" \
  -H "Content-Type: application/json" \
  -d '{
    "input": "Hello, this is a test of text to speech!",
    "model": "speaches-ai/Kokoro-82M-v1.0-ONNX",
    "voice": "af_heart",
    "language": "en-us",
    "response_format": "mp3",
    "speed": 1.0
  }' --output speech.mp3
```

**cURL Example (French):**
```bash
curl -X POST "http://localhost:8030/v1/audio/speech" \
  -H "Authorization: Bearer your-api-key" \
  -H "Content-Type: application/json" \
  -d '{
    "input": "Bonjour, ceci est un test de texte vers voix!",
    "model": "speaches-ai/Kokoro-82M-v1.0-ONNX",
    "voice": "ff_siwis",
    "language": "fr-fr",
    "response_format": "mp3",
    "speed": 1.0
  }' --output speech_fr.mp3
```

---

### Speech Timestamps

**POST** `/v1/audio/speech/timestamps`

Extract word-level timestamps from audio.

**Request (multipart/form-data):**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `file` | file | Yes | Audio file to analyze |

**cURL Example:**
```bash
curl -X POST "http://localhost:8030/v1/audio/speech/timestamps" \
  -H "Authorization: Bearer your-api-key" \
  -F "file=@audio.mp3"
```

## 🎯 Usage Examples

### Python Example

```python
import requests

BASE_URL = "http://localhost:8030/v1"
API_KEY = "your-api-key"
HEADERS = {"Authorization": f"Bearer {API_KEY}"}

# Transcription
def transcribe_audio(file_path: str) -> dict:
    with open(file_path, "rb") as f:
        response = requests.post(
            f"{BASE_URL}/audio/transcriptions",
            headers=HEADERS,
            files={"file": f},
            data={
                "model": "Systran/faster-whisper-small",
                "response_format": "verbose_json"
            }
        )
    return response.json()

# Text-to-Speech
def text_to_speech(text: str, output_path: str) -> None:
    response = requests.post(
        f"{BASE_URL}/audio/speech",
        headers={**HEADERS, "Content-Type": "application/json"},
        json={
            "input": text,
            "model": "speaches-ai/Kokoro-82M-v1.0-ONNX",
            "voice": "af_heart",
            "language": "en-us",
            "response_format": "mp3"
        }
    )
    with open(output_path, "wb") as f:
        f.write(response.content)

# Usage
result = transcribe_audio("audio_example.mp3")
print(result["text"])

text_to_speech("Hello world!", "output.mp3")
```

### JavaScript/Node.js Example

```javascript
const FormData = require('form-data');
const fs = require('fs');
const axios = require('axios');

const BASE_URL = 'http://localhost:8030/v1';
const API_KEY = 'your-api-key';

// Transcription
async function transcribeAudio(filePath) {
  const form = new FormData();
  form.append('file', fs.createReadStream(filePath));
  form.append('model', 'Systran/faster-whisper-small');
  form.append('response_format', 'verbose_json');

  const response = await axios.post(`${BASE_URL}/audio/transcriptions`, form, {
    headers: {
      ...form.getHeaders(),
      'Authorization': `Bearer ${API_KEY}`
    }
  });
  return response.data;
}

// Text-to-Speech
async function textToSpeech(text, outputPath) {
  const response = await axios.post(`${BASE_URL}/audio/speech`, {
    input: text,
    model: 'speaches-ai/Kokoro-82M-v1.0-ONNX',
    voice: 'af_heart',
    language: 'en-us',
    response_format: 'mp3'
  }, {
    headers: {
      'Authorization': `Bearer ${API_KEY}`,
      'Content-Type': 'application/json'
    },
    responseType: 'arraybuffer'
  });
  
  fs.writeFileSync(outputPath, response.data);
}
```

## 🧠 Models

### Speech-to-Text (Whisper)

| Model | Size | Languages | Speed | Accuracy |
|-------|------|-----------|-------|----------|
| `Systran/faster-whisper-small` | ~500MB | 99+ | Fast | Good |
| `Systran/faster-whisper-medium` | ~1.5GB | 99+ | Medium | Better |
| `Systran/faster-whisper-large-v3` | ~3GB | 99+ | Slow | Best |

### Text-to-Speech (Kokoro)

| Model | Size | Languages | Quality |
|-------|------|-----------|---------|
| `speaches-ai/Kokoro-82M-v1.0-ONNX` | ~82MB | EN, FR, ES, etc. | High |

Models are automatically downloaded to the `cache/hub/` directory on first use.

## 🔧 Troubleshooting

### Common Issues

**1. GPU Not Detected**
```bash
# Verify NVIDIA runtime
docker info | grep -i runtime

# Check GPU access
docker run --rm --gpus all nvidia/cuda:12.0-base nvidia-smi
```

**2. Out of VRAM**
- Reduce `UVICORN_WORKERS` to 1
- Use smaller models (e.g., `faster-whisper-small`)
- Set `WHISPER_COMPUTE_TYPE=int8` for lower VRAM usage

**3. Slow First Request**
- Models are downloaded and loaded on first use
- Subsequent requests will be faster
- Use `WHISPER_TTL=-1` to keep models in memory

**4. Authentication Errors**
- Ensure `API_KEY` in `.env` matches the Bearer token
- Leave `API_KEY` empty to disable authentication

### Logs

```bash
# View container logs
docker compose logs -f speaches

# Check container status
docker compose ps
```

## 📖 Additional Resources

- [Speaches AI GitHub](https://github.com/speaches-ai/speaches)
- [Faster Whisper](https://github.com/SYSTRAN/faster-whisper)
- [OpenAI Audio API Reference](https://platform.openai.com/docs/api-reference/audio)
- [Postman Collection](./K%20-%20Speaches%20-%20Audio.postman_collection.json)

## 📄 License

This service uses the [Speaches AI](https://github.com/speaches-ai/speaches) Docker image. Please refer to their repository for licensing information.