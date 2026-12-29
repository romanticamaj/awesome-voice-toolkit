<div align="center">

# 🎙️ Awesome Voice / TTS / Audio control

**Open-source TTS, voice cloning, conversion, ASR and speech enhancement.**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![tools](https://img.shields.io/badge/tools-69-blue) ![license](https://img.shields.io/badge/data-CC0--1.0-lightgrey) ![updated](https://img.shields.io/badge/updated-2026--12--28-green) [![awesome-hub-gh](https://img.shields.io/badge/family-awesome--hub--gh-purple)](https://github.com/romanticamaj/awesome-hub-gh)

[繁體中文](README.zh-TW.md)

</div>

A **task-indexed, machine-readable** map of open-source tools. Every entry is verified against its source, carries license and agent-readiness facts, and is refreshed weekly from the GitHub API. Data: [`data/tools.json`](data/tools.json).

> Part of **[awesome-hub-gh](https://github.com/romanticamaj/awesome-hub-gh)** — the family of awesome lists curated by Gary Hsieh ([@romanticamaj](https://github.com/romanticamaj)), one shared schema and review process: 🎬 [Video & Animation](https://github.com/romanticamaj/awesome-video-toolkit) · 🌀 [UI Motion & Design Skills](https://github.com/romanticamaj/awesome-ui-motion-skills) · 🎵 [Music Generation](https://github.com/romanticamaj/awesome-music-gen-toolkit) · 🖼️ [Image Generation](https://github.com/romanticamaj/awesome-image-gen-toolkit) · 🤖 [AI Agents & Agent Infra](https://github.com/romanticamaj/awesome-agent-toolkit) · 🎛️ [Audio Dev & DAW](https://github.com/romanticamaj/awesome-audio-dev-toolkit)

## Contents

- [I want to…](#want)
- [Tools by task](#by-task)
  - [Voice](#task-voice)
  - [Speech-to-text](#task-captions-asr)
  - [Word-level timestamps](#task-captions-word-timing)
  - [Denoise / speech enhancement](#task-audio-denoise)
  - [Meta](#task-meta)
- [By pipeline stage](#by-stage)
- [Watch & deprecated](#watch)
- [Legend](#legend)
- [For AI agents](#agents)
- [Contributing](#contributing)

<a id="want"></a>
## I want to…

- **Voice** — [Text-to-speech](#task-voice-tts) (30) · [Zero/few-shot voice cloning](#task-voice-clone) (14) · [Voice conversion (speech/singing)](#task-voice-conversion) (2) · [Multi-speaker dialogue / podcast](#task-voice-dialogue) (4) · [Real-time voice agents](#task-voice-agent) (7)
- **Speech-to-text** — [Speech-to-text](#task-captions-asr) (21)
- **Word-level timestamps** — [Word-level timestamps](#task-captions-word-timing) (2)
- **Denoise / speech enhancement** — [Denoise / speech enhancement](#task-audio-denoise) (3)
- **Meta** — [Other curated lists](#task-meta-collection) (1)

<a id="by-task"></a>
## Tools by task

<a id="task-voice"></a>
### Voice

<a id="task-voice-tts"></a>
#### Text-to-speech

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [VoiceStudio](https://github.com/debpalash/VoiceStudio) | app | 136.7k | 🟡 | 🤖 | VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloning, voice design, video dubbing, dictation, transcription & audiobook creation in 646 languages. |
| [GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS) 🏠 | model | 65.5k | 🟢 | — | Few-shot voice cloning & TTS — 1 minute of voice data trains a good model |
| [VibeVoice](https://github.com/microsoft/VibeVoice) 🏠 | model | 58.0k | 🟢 | 📚 | Microsoft's long-form multi-speaker conversational speech generation |
| [VoxCPM](https://github.com/OpenBMB/VoxCPM) | model | 44.9k | 🟢 | 📚 | VoxCPM2: Tokenizer-Free TTS for Multilingual Speech Generation, Creative Voice Design, and True-to-Life Cloning |
| [ChatTTS](https://github.com/2noise/ChatTTS) 🏠 | model | 40.2k | 🟡 | 📚 | Generative speech model for daily dialogue (Chinese & English) |
| [Fish Speech / OpenAudio](https://github.com/fishaudio/fish-speech) 🏠 | model | 34.4k | 🟠¹ | 📚 | SOTA open-source multilingual TTS with zero-shot voice cloning |
| [Chatterbox](https://github.com/resemble-ai/chatterbox) 🏠 | model | 29.3k | 🟢 | 📚 | Resemble AI's open TTS with emotion control and zero-shot cloning |
| [IndexTTS](https://github.com/index-tts/index-tts) 🏠 | model | 25.7k | 🟠¹ | ⌨️ | bilibili's industrial-grade controllable zero-shot TTS |
| [CosyVoice](https://github.com/QwenAudio/CosyVoice) 🏠 | model | 25.0k | 🟢 | 📚 | Multilingual large voice generation model with inference, training and deployment |
| [ebook2audiobook](https://github.com/DrewThomasson/ebook2audiobook) | app | 21.0k | 🟢 | 📚 | Generate audiobooks from e-books, 50+ TTS engines with voice cloning and 1696 languages! |
| [VideoLingo](https://github.com/Huanshere/VideoLingo) 🏠 | app | 19.9k | 🟢 | — | Netflix-level subtitle cutting, translation, alignment and dubbing, one click |
| [Dia](https://github.com/nari-labs/dia) 🏠 👀 | model | 19.4k | 🟢 | 📚 | 1.6B TTS that generates realistic multi-speaker dialogue in one pass |
| [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) | library | 17.0k | 🟢 | 📚 | Speech-to-text, text-to-speech, speaker diarization, speech enhancement, source separation, and VAD using next-gen Kaldi with onnxruntime without Internet connection. Support embedded systems, Android |
| [F5-TTS](https://github.com/SWivid/F5-TTS) 🏠 | model | 15.8k | 🟢 | ⌨️ | Flow-matching TTS with zero-shot cloning, fast inference |
| [Kokoro](https://github.com/hexgrad/kokoro) 🏠 👀 | model | 11.1k | 🟢 | 📚 | 82M-parameter open-weight TTS — small, fast, good quality |
| [higgs-audio](https://github.com/boson-ai/higgs-audio) | model | 8.4k | 🟢 | 📚 | Text-audio foundation model from Boson AI |
| [Piper](https://github.com/OHF-Voice/piper1-gpl) 🏠 | CLI | 6.8k | 🟡 | ⌨️📚 | Fast local neural TTS (ONNX) that runs on CPU / Raspberry Pi |
| [neutts](https://github.com/neuphonic/neutts) | model | 6.7k | ⚪ | 📚 | On-device TTS model by Neuphonic |
| [audio.cpp](https://github.com/0xShug0/audio.cpp) | framework | 5.2k | 🟢 | ⌨️📚 | All-in-one pure C++ inference engine for audio models powered by ggml, supporting TTS, voice cloning, ASR, and multi-model recipes. |
| [RealtimeTTS](https://github.com/KoljaB/RealtimeTTS) | library | 4.1k | 🟢 | 📚 | Converts text to speech in realtime |
| [VieNeu-TTS](https://github.com/pnnbao97/VieNeu-TTS) | model | 4.1k | 🟢 | 📚 | Vietnamese TTS with instant voice cloning • On-device • Real-time CPU inference • 48kHz audio quality • Chuyển văn bản thành giọng nói tiếng Việt • Text to speech tiếng Việt • TTS tiếng Việt  |
| [yovoice](https://github.com/leemysw/yovoice) | app | 2.7k | 🟢 | 🤖 | Open-source local AI audio & music studio for macOS & Windows. TTS, voice cloning, songs with lyrics, and multi-track scores — 100% offline, zero API fees. |
| [Coqui TTS (idiap fork)](https://github.com/idiap/coqui-ai-TTS) 🏠 | library | 2.4k | 🟡 | ⌨️📚 | Deep-learning TTS toolkit (XTTS etc.) — maintained fork, PyPI coqui-tts |
| [breeze-tts](https://github.com/breezeblue-ai/breeze-tts) | model | 2.1k | 🟢 | 📚 | Official PyTorch inference for Breeze TTS 2 |
| [Breeze-TTS-2.cpp](https://github.com/HoppouAI/Breeze-TTS-2.cpp) | CLI | 243 | 🟢 | ⌨️📚 | Pure C++ GGUF runtime for Breeze TTS 2 (bilingual English and Mandarin) with voice design and cloning; runs on NVIDIA/AMD/Intel via Vulkan without Python. |
| [Reverb-TTS](https://github.com/software-mansion-labs/Reverb-TTS) | model | 138 | 🟠¹ | 📚 | Lightweight 297M TTS with zero-shot voice cloning from 3-10 s of speech, 7 languages, built for edge devices (code Apache-2.0, weights CC BY-NC 4.0) |
| [Glassvoice](https://github.com/nicholaslocascio/glassvoice) | model | 83 | 🟢 | 📚 | TTS from a 3D anatomically accurate vocal-tract simulation driven by muscles and a 3.5M-parameter neural motor network; runs locally in the browser via WebAssembly |
| [breeze-tts-zhtw](https://github.com/romanticamaj/breeze-tts-zhtw) 🏠 | app | 5 | 🟢 | — | Breeze TTS 2 for Traditional Chinese — voice-clone web UI, 繁→簡, auto reference transcription, Docker (upstream as submodule) |
| [BlueMagpie-TTS V2 (藍鵲)](https://github.com/OpenFormosa/BlueMagpie-TTS-v2) | model | 4 | 🟢 | ⌨️📚 | Open-source TTS for Taiwan Mandarin, Mandarin–English code-switching, and Taiwanese Hokkien (Taigi) with inline control over pronunciation (Tâi-lô), duration, pauses, and stress. |
| [taiwanese-hokkien-tts](https://github.com/terry990824-arch/taiwanese-hokkien-tts) | model | 0 | 🟠 | 📚 | Experimental v1 Taiwanese Hokkien TTS built on GPT-SoVITS with a Taiwanese Hokkien text frontend (code MIT, released weights CC BY-SA 4.0) |

<a id="task-voice-clone"></a>
#### Zero/few-shot voice cloning

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS) 🏠 | model | 65.5k | 🟢 | — | Few-shot voice cloning & TTS — 1 minute of voice data trains a good model |
| [OpenVoice](https://github.com/myshell-ai/OpenVoice) 🏠 👀 | model | 38.5k | 🟢 | 📚 | Instant voice cloning with tone-color transfer across languages |
| [Fish Speech / OpenAudio](https://github.com/fishaudio/fish-speech) 🏠 | model | 34.4k | 🟠¹ | 📚 | SOTA open-source multilingual TTS with zero-shot voice cloning |
| [Chatterbox](https://github.com/resemble-ai/chatterbox) 🏠 | model | 29.3k | 🟢 | 📚 | Resemble AI's open TTS with emotion control and zero-shot cloning |
| [IndexTTS](https://github.com/index-tts/index-tts) 🏠 | model | 25.7k | 🟠¹ | ⌨️ | bilibili's industrial-grade controllable zero-shot TTS |
| [CosyVoice](https://github.com/QwenAudio/CosyVoice) 🏠 | model | 25.0k | 🟢 | 📚 | Multilingual large voice generation model with inference, training and deployment |
| [OmniVoice](https://github.com/k2-fsa/OmniVoice) | model | 18.9k | 🟢 | 📚 | High-Quality Voice Cloning TTS for 600+ Languages |
| [F5-TTS](https://github.com/SWivid/F5-TTS) 🏠 | model | 15.8k | 🟢 | ⌨️ | Flow-matching TTS with zero-shot cloning, fast inference |
| [audio.cpp](https://github.com/0xShug0/audio.cpp) | framework | 5.2k | 🟢 | ⌨️📚 | All-in-one pure C++ inference engine for audio models powered by ggml, supporting TTS, voice cloning, ASR, and multi-model recipes. |
| [Coqui TTS (idiap fork)](https://github.com/idiap/coqui-ai-TTS) 🏠 | library | 2.4k | 🟡 | ⌨️📚 | Deep-learning TTS toolkit (XTTS etc.) — maintained fork, PyPI coqui-tts |
| [HachiMic](https://github.com/Hajimi0721owo/HachiMic) | app | 379 | 🟢 | ⌨️ | Local voice studio for AI agents: voice cloning, line-by-line dubbing and real-time voice chat (Mac MLX / Windows CUDA), with a web UI and agent CLI |
| [Breeze-TTS-2.cpp](https://github.com/HoppouAI/Breeze-TTS-2.cpp) | CLI | 243 | 🟢 | ⌨️📚 | Pure C++ GGUF runtime for Breeze TTS 2 (bilingual English and Mandarin) with voice design and cloning; runs on NVIDIA/AMD/Intel via Vulkan without Python. |
| [Reverb-TTS](https://github.com/software-mansion-labs/Reverb-TTS) | model | 138 | 🟠¹ | 📚 | Lightweight 297M TTS with zero-shot voice cloning from 3-10 s of speech, 7 languages, built for edge devices (code Apache-2.0, weights CC BY-NC 4.0) |
| [Voice Studio](https://github.com/nasa8x/voice-studio) | app | 115 | 🟢 | 🔌📚 | Local-first open-source ElevenLabs alternative: voice cloning, personas from text, dubbing, audiobooks, long-form transcription, OpenAI-compatible REST API and native MCP server |

<a id="task-voice-conversion"></a>
#### Voice conversion (speech/singing)

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [RVC WebUI](https://github.com/RVC-Project/Retrieval-based-Voice-Conversion-WebUI) 🏠 | app | 39.8k | 🟢 | — | Retrieval-based voice conversion — train a voice model from ~10 min of data |
| [Applio](https://github.com/IAHispano/Applio) | app | 4.3k | 🟢 | — | A simple, high-quality voice conversion tool focused on ease of use and performance. |

<a id="task-voice-dialogue"></a>
#### Multi-speaker dialogue / podcast

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [VibeVoice](https://github.com/microsoft/VibeVoice) 🏠 | model | 58.0k | 🟢 | 📚 | Microsoft's long-form multi-speaker conversational speech generation |
| [ChatTTS](https://github.com/2noise/ChatTTS) 🏠 | model | 40.2k | 🟡 | 📚 | Generative speech model for daily dialogue (Chinese & English) |
| [Dia](https://github.com/nari-labs/dia) 🏠 👀 | model | 19.4k | 🟢 | 📚 | 1.6B TTS that generates realistic multi-speaker dialogue in one pass |
| [LiquidLilly-stack](https://github.com/mahiatlinux/LiquidLilly-stack) | framework | 209 | 🟢 | 📚 | Stack for local full-duplex speech-to-speech calls with LiquidLilly: interrupt mid-sentence or keep talking while it answers; browser client, inference and INT8 quantization (v1 experimental) |

<a id="task-voice-agent"></a>
#### Real-time voice agents

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [LiveKit Agents](https://github.com/livekit/agents) | framework | 16.1k | 🟢 | 📚 | A framework for building realtime voice AI agents 🤖🎙️📹  |
| [ten-framework](https://github.com/TEN-framework/ten-framework) | framework | 11.3k | ⚪ | 📚 |  Open-source framework for conversational voice AI agents |
| [Luna-Translator](https://github.com/VUILabsAI/Luna-Translator) | app | 8.7k | 🟢 | 📚 | LunaLingo: Live Translation (小月翻译, formerly Luna Translator / Luna 同传) — Real-time speech-to-speech simultaneous interpreting across Web, iOS, macOS & Android (Luna API, OpenAI Realtime, Gemini Live). |
| [qwen-audio-agent](https://github.com/QwenAudio/qwen-audio-agent) | framework | 3.5k | 🟢 | 📚 | A realtime voice runtime that keeps Agents talking, working, and present.  Real-time Voice Runtime for AI Agents |
| [parlor](https://github.com/fikrikarim/parlor) | app | 2.1k | 🟢 | — | On-device, real-time multimodal AI with features similar to GPT-Live |
| [Haru](https://github.com/higurashi-ai/Haru) | model | 1.5k | 🟢 | 📚 | Low-latency, multilingual, full-duplex spoken dialogue foundation model (Haru-4B, 133 ms frames). |
| [AmphionLive](https://github.com/AmphionTeam/AmphionLive) | framework | 531 | 🟢 | ⌨️📚 | Open-source full-duplex voice interaction agent (models, data, and harness) that calls tools while speaking and integrates with Claude Code, Codex CLI, and Pi. |

<a id="task-captions-asr"></a>
### Speech-to-text

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Whisper](https://github.com/openai/whisper) | model | 116.5k | 🟢 | ⌨️📚 | Robust speech recognition (with word timestamps) |
| [whisper.cpp](https://github.com/ggml-org/whisper.cpp) | library | 56.6k | 🟢 | 📚 | Port of OpenAI's Whisper model in C/C++ |
| [Handy](https://github.com/cjpais/Handy) | app | 44.1k | 🟢 | — | A free, open source, and extensible speech-to-text application that works completely offline. |
| [faster-whisper](https://github.com/SYSTRAN/faster-whisper) 🏠 | library | 27.9k | 🟢 | 📚 | Whisper transcription reimplemented with CTranslate2 — faster, less memory |
| [WhisperX](https://github.com/m-bain/whisperX) 🏠 | CLI | 27.2k | 🟢 | ⌨️📚 | ASR with word-level timestamps and speaker diarization |
| [Buzz](https://github.com/chidiwilliams/buzz) 🏠 | app | 23.7k | 🟢 | — | Offline desktop transcription & translation powered by Whisper |
| [FunASR](https://github.com/modelscope/FunASR) | framework | 21.5k | 🟢 | 🔌 | Open-source speech recognition toolkit for training, inference, streaming ASR, VAD, punctuation, speaker diarization pipelines, and OpenAI-compatible/MCP serving. |
| [VideoCaptioner 卡卡字幕助手](https://github.com/WEIFENG2333/VideoCaptioner) 🏠 | app | 16.9k | 🟡 | 🤖 | LLM-powered subtitle assistant: transcribe, segment, correct, translate, burn in |
| [FluidVoice](https://github.com/altic-dev/FluidVoice) | app | 13.9k | 🟡 | — | Fastest and only macOS Dictation app with on-device STT and custom trained AI enhancement model. Windows, iOS testflight!  Android, Linux waitlist open! A local Wispr Flow alternative. Follow https:// |
| [Hex](https://github.com/anomalyco/hex) | app | 12.2k | 🟢 | — | Cross-platform local voice dictation app (macOS, Windows, Linux): hold a hotkey to speak and paste, with Traditional Chinese UI support. |
| [AutoCut](https://github.com/mli/autocut) 🏠 | CLI | 7.9k | 🟢 | ⌨️ | Edit video by editing its transcript in a text editor |
| [Cicada (知了)](https://github.com/wquguru/cicada) | app | 4.9k | 🟢 | — | Free open-source live bilingual subtitles, simultaneous interpretation, and AI meeting notes from system audio across macOS, Windows, Linux, and Android. |
| [flycut-caption](https://github.com/x007xyz/flycut-caption) | library | 1.8k | ⚪ | 📚 | A complete video subtitle editing React component with AI-powered speech recognition and visual editing capabilities. |
| [Fun-ASR](https://github.com/QwenAudio/Fun-ASR) | model | 1.6k | 🟢 | 📚 | Fun-ASR speech recognition models, with native Hugging Face Transformers support for Fun-ASR-Nano and separate FunASR, vLLM and llama.cpp deployment paths. |
| [FireRedASR2S](https://github.com/FireRedTeam/FireRedASR2S) | model | 764 | 🟢 | 📚 | A SOTA Industrial-Grade All-in-One ASR system with ASR, VAD, LID, and Punc modules. FireRedASR2 supports Chinese (Mandarin, 20+ dialects/accents), English, code-switching, and both speech and singing  |
| [Taiwan Tongues ASR CE](https://github.com/adi-gov-tw/Taiwan-Tongues-ASR-CE) | model | 128 | 🟢 | 📚 | Open ASR for Taiwan's languages: Mandarin, Taiwanese Hokkien, Hakka and English, with training/fine-tuning scripts and offline + streaming API services |
| [BlackBear-ASR (黑熊)](https://github.com/OpenFormosa/blackbear-asr) | model | 45 | 🟢 | ⌨️📚 | Open-source streaming ASR model that recognizes both Taiwanese Mandarin and Taiwanese Hokkien (Taigi) in a single model. |
| [ListenMiao](https://github.com/Scorpio-meow/ListenMiao) | app | 5 | 🟢 | 🤖🔌⌨️ | Local subtitle and transcription tool powered by Breeze ASR 25/26 for Taiwanese Mandarin, code-switching, and Taiwanese Hokkien, with diarization, SRT export, CLI, MCP, and Agent Skill. |
| [Breeze ASR 25](https://huggingface.co/MediaTek-Research/Breeze-ASR-25) 🏠 | model | 🤗 | 🟢 | 📚 | MediaTek Research ASR fine-tuned from Whisper large-v2 for Taiwanese Mandarin & code-switching |
| [asr-crosscheck](https://github.com/romanticamaj/asr-crosscheck) 🏠 | CLI | 0 | 🟢 | ⌨️ | Cross-model transcription for recordings a single ASR pass can't handle — flags only the segments a human needs to review |
| [haoji](https://github.com/romanticamaj/haoji) 🏠 | app | 0 | 🟢 | — | 好記 — account-free Traditional-Chinese meeting recorder. iOS/Android app + self-hosted GPU backend (Breeze ASR, pyannote, Ollama) with a web control console. |

<a id="task-captions-word-timing"></a>
### Word-level timestamps

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Whisper](https://github.com/openai/whisper) | model | 116.5k | 🟢 | ⌨️📚 | Robust speech recognition (with word timestamps) |
| [WhisperX](https://github.com/m-bain/whisperX) 🏠 | CLI | 27.2k | 🟢 | ⌨️📚 | ASR with word-level timestamps and speaker diarization |

<a id="task-audio-denoise"></a>
### Denoise / speech enhancement

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [DeepFilterNet](https://github.com/Rikorose/DeepFilterNet) 🏠 | model | 5.3k | 🟢 | ⌨️📚 | Real-time noise suppression using deep filtering |
| [Inworld Voice Isolator](https://github.com/inworld-ai/voice-isolator) | model | 744 | 🟢 | 📚 | Apache-2.0 48 kHz voice isolation models (64M offline and 58M real-time) for separating clean speech from background noise and mixed audio. |
| [openaudiofix](https://github.com/romanticamaj/openaudiofix) 🏠 | app | 0 | 🟢 | — | Repair damaged recordings on your own computer: rebuild clipped peaks, fix dropouts, remove noise, keep only speech. Samples outside repairs stay bit-exact. |

<a id="task-meta"></a>
### Meta

<a id="task-meta-collection"></a>
#### Other curated lists

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [awesome-ai-voice](https://github.com/wildminder/awesome-ai-voice) | list | 595 | 🟢 | — | List of open-source TTS, voice cloning, and music generation models |

<a id="by-stage"></a>
## By pipeline stage

| Stage | Tools |
|---|---|
| Synthesize | [GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS) · [VibeVoice](https://github.com/microsoft/VibeVoice) · [ChatTTS](https://github.com/2noise/ChatTTS) · [Fish Speech / OpenAudio](https://github.com/fishaudio/fish-speech) · [Chatterbox](https://github.com/resemble-ai/chatterbox) · [IndexTTS](https://github.com/index-tts/index-tts) · [CosyVoice](https://github.com/QwenAudio/CosyVoice) · [Dia](https://github.com/nari-labs/dia) · [F5-TTS](https://github.com/SWivid/F5-TTS) · [Kokoro](https://github.com/hexgrad/kokoro) · [Piper](https://github.com/OHF-Voice/piper1-gpl) · [Coqui TTS (idiap fork)](https://github.com/idiap/coqui-ai-TTS) |
| Convert / clone | [GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS) · [RVC WebUI](https://github.com/RVC-Project/Retrieval-based-Voice-Conversion-WebUI) · [OpenVoice](https://github.com/myshell-ai/OpenVoice) |

<a id="watch"></a>
## Watch & deprecated

| Tool | Status | Why |
|---|---|---|
| [Bark](https://github.com/suno-ai/bark) | ⛔ deprecated | no push for 861 days |
| [Dia](https://github.com/nari-labs/dia) | 👀 watch | no push for 404 days |
| [Kokoro](https://github.com/hexgrad/kokoro) | 👀 watch | no push for 509 days |
| [OpenVoice](https://github.com/myshell-ai/OpenVoice) | 👀 watch | no push for 618 days |

<a id="legend"></a>
## Legend

- **Agent:** 🤖 ships agent skill(s) · 🔌 MCP server · ⌨️ CLI · 📚 library / API · 🧩 plugin manifest (Claude / Codex / Cursor)
- **License:** 🟢 permissive / public domain · 🟡 copyleft (GPL/AGPL/MPL) · 🟠 custom: source-available, model licence or mixed — read terms · ⚪ not stated · ¹ commercial use conditional
- **Status:** 👀 watch · 💤 no push in 12+ months · 🗄️ archived · ⛔ deprecated (kept for reference)
- **Curator verdict:** 🏛 official (by the tool's authors) · 🎯 differentiated · ⚖️ borderline
- 🏠 made by the list maintainer (Gary Hsieh) · ⭐ GitHub stars, refreshed weekly · 🤗 Hugging Face-hosted

<a id="agents"></a>
## For AI agents

The whole list is one JSON file — point your agent at it instead of scraping this page.

```bash
curl -sL https://raw.githubusercontent.com/romanticamaj/awesome-voice-toolkit/main/data/tools.json | jq '.tools[] | select(.tasks[] == "voice.tts") | {name, url, install, agent_score}'
```

Schema: [`schema/v3/tools.schema.json`](https://github.com/romanticamaj/awesome-hub-gh/blob/main/schema/v3/tools.schema.json) · Every entry has `tasks`, `interfaces`, `license.class`, `agent` and `usage` fields.

<a id="contributing"></a>
## Contributing

New tool? Open a [**New tool** issue](https://github.com/romanticamaj/awesome-hub-gh/issues/new?template=new-tool.yml) in the hub repo (pick list `voice`). A bot queues it and a human approves every addition and removal in the weekly review — see [GOVERNANCE.md](https://github.com/romanticamaj/awesome-hub-gh/blob/main/GOVERNANCE.md) and [CONTRIBUTING.md](https://github.com/romanticamaj/awesome-hub-gh/blob/main/CONTRIBUTING.md).

## License

List data and text: [CC0-1.0](LICENSE). Each listed project has its own license — check before use.

<sub>Generated by `scripts/generate.py` from `data/` on 2026-12-28. Do not edit by hand.</sub>
