# Voice Assistant with Whisper & ElevenLabs | RAG Chatbot with Speech-to-Text & Text-to-Speech

**A voice-enabled RAG (Retrieval-Augmented Generation) chatbot** that answers questions using OpenAI Whisper for speech recognition, GPT for answers, and ElevenLabs for natural voice output. Built with Streamlit and Activeloop Deep Lake.

---

## Author & Contact

| | |
|---|---|
| **Author** | KuchikiRenji |
| **Email** | [KuchikiRenji@outlook.com](mailto:KuchikiRenji@outlook.com) |
| **GitHub** | [github.com/KuchikiRenji](https://github.com/KuchikiRenji) |
| **Discord** | `kuchiki_renji` |

---

## What This Project Does

This is a **voice assistant and RAG chatbot** that:

- **Listens**: Record your question with your microphone or type it.
- **Transcribes**: Uses the **OpenAI Whisper API** to convert speech to text.
- **Answers**: Uses **OpenAI GPT** with a **Deep Lake vector database** (RAG) over the Apache JMeter user manual.
- **Speaks**: Uses the **ElevenLabs API** to turn the answer into natural **text-to-speech** (MP3) and plays it in the browser.

You get both **text and audio responses** in a simple **Streamlit** web UI.

---

## Features

- **Speech-to-text**: Record voice queries via microphone; Whisper transcribes them.
- **Text input**: Type questions directly if you prefer.
- **RAG over docs**: Embeddings and vector search (Deep Lake) over scraped Apache JMeter documentation.
- **Text-to-speech**: ElevenLabs generates spoken replies (e.g. voice “Bella”).
- **Streamlit UI**: Single-page chat with history and audio playback.

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Speech-to-text** | OpenAI Whisper API |
| **LLM** | OpenAI GPT-3.5-turbo (LangChain) |
| **Vector DB** | Activeloop Deep Lake |
| **Text-to-speech** | ElevenLabs API |
| **Web UI** | Streamlit, streamlit-chat, audio-recorder-streamlit |
| **Data** | Scraped Apache JMeter user manual (BeautifulSoup) |

---

## Prerequisites

- **Python 3** (3.8+)
- API keys / tokens:
  - **OpenAI** (Whisper + GPT)
  - **ElevenLabs** (TTS; free tier ~10,000 characters/month)
  - **Activeloop** (token + Organization ID)

---

## Quick Start

### 1. Clone and install

```bash
git clone https://github.com/KuchikiRenji/voice-assistant-whisper-elevenlabs.git
cd voice-assistant-whisper-elevenlabs
pip install -r requirements.txt
```

### 2. Configure environment

- Copy `.env.example` to `.env`.
- Fill in your keys:

| Variable | Description |
|----------|-------------|
| `OPENAI_API_KEY` | [Get from OpenAI](https://platform.openai.com/login) |
| `ELEVEN_API_KEY` | [Get from ElevenLabs](https://elevenlabs.io/app/sign-in) |
| `ACTIVELOOP_TOKEN` | [Activeloop token](https://auth.activeloop.ai/login) |
| `ACTIVELOOP_ORG_ID` | Your Activeloop username / org ID |

### 3. Build the knowledge base (one-time)

Scrape and embed the Apache JMeter user manual into Deep Lake:

```bash
python scrape.py
```

### 4. Run the voice assistant

```bash
streamlit run chat.py
```

Open the URL shown in the terminal (e.g. `http://localhost:8501`). You can record a question, transcribe it, or type it; the assistant will reply with text and spoken audio.

---

## Example Query

- **Example**: *"What are listeners in Apache JMeter?"*
- **Flow**: Record or type → Whisper transcribes (if voice) → RAG retrieves from JMeter docs → GPT answers → ElevenLabs speaks the reply.

---

## Project Structure

```
voice-assistant-whisper-elevenlabs/
├── README.md
├── requirements.txt
├── .env.example
├── scrape.py    # Scrapes JMeter docs, embeds into Deep Lake
└── chat.py      # Streamlit app: voice/text input, RAG, TTS
```

---

## License

See repository for license details.

---

## Keywords (for discoverability)

Voice assistant, Whisper, ElevenLabs, OpenAI, RAG, retrieval-augmented generation, speech-to-text, text-to-speech, Streamlit, Deep Lake, LangChain, chatbot, Apache JMeter, Python.
