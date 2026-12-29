<div align="center">

# 🎙️ Awesome 聲音／TTS／語音控制

**開源的語音合成、聲音複製、變聲、語音辨識與人聲增強**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![tools](https://img.shields.io/badge/tools-69-blue) ![license](https://img.shields.io/badge/data-CC0--1.0-lightgrey) ![updated](https://img.shields.io/badge/更新-2026--12--28-green) [![awesome-hub-gh](https://img.shields.io/badge/family-awesome--hub--gh-purple)](https://github.com/romanticamaj/awesome-hub-gh)

[English](README.md)

</div>

**依任務索引、機器可讀**的開源工具地圖。每筆資料都對照原始來源驗證過，附授權與 agent 支援資訊，並每週從 GitHub API 自動更新。資料檔：[`data/tools.json`](data/tools.json)。

> 屬於 **[awesome-hub-gh](https://github.com/romanticamaj/awesome-hub-gh)**——Gary Hsieh（[@romanticamaj](https://github.com/romanticamaj)）策展的 awesome 清單系列，共用同一套 schema 與審核流程： 🎬 [影片與動畫](https://github.com/romanticamaj/awesome-video-toolkit) · 🌀 [UI 動態與設計 Skill](https://github.com/romanticamaj/awesome-ui-motion-skills) · 🎵 [音樂生成](https://github.com/romanticamaj/awesome-music-gen-toolkit) · 🖼️ [影像生成](https://github.com/romanticamaj/awesome-image-gen-toolkit) · 🤖 [AI Agent 與基礎設施](https://github.com/romanticamaj/awesome-agent-toolkit) · 🎛️ [音訊開發與 DAW](https://github.com/romanticamaj/awesome-audio-dev-toolkit)

## 目錄

- [我想要…](#want)
- [依任務分類](#by-task)
  - [聲音](#task-voice)
  - [語音辨識](#task-captions-asr)
  - [逐字時間軸](#task-captions-word-timing)
  - [降噪／人聲增強](#task-audio-denoise)
  - [其他清單](#task-meta)
- [依製作階段](#by-stage)
- [觀察中與已淘汰](#watch)
- [圖例](#legend)
- [給 AI agent 用](#agents)
- [參與貢獻](#contributing)

<a id="want"></a>
## 我想要…

- **聲音** — [語音合成（TTS）](#task-voice-tts) (30) · [聲音複製](#task-voice-clone) (14) · [變聲（說話／歌聲）](#task-voice-conversion) (2) · [多人對話／Podcast](#task-voice-dialogue) (4) · [即時語音 agent](#task-voice-agent) (7)
- **語音辨識** — [語音辨識](#task-captions-asr) (21)
- **逐字時間軸** — [逐字時間軸](#task-captions-word-timing) (2)
- **降噪／人聲增強** — [降噪／人聲增強](#task-audio-denoise) (3)
- **其他清單** — [其他精選清單](#task-meta-collection) (1)

<a id="by-task"></a>
## 依任務分類

<a id="task-voice"></a>
### 聲音

<a id="task-voice-tts"></a>
#### 語音合成（TTS）

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [VoiceStudio](https://github.com/debpalash/VoiceStudio) | 應用程式 | 136.7k | 🟡 | 🤖 | 開源、完全本機的 ElevenLabs 替代品：聲音複製、聲音設計、影片配音、聽寫、轉錄與有聲書 |
| [GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS) 🏠 | 模型 | 65.5k | 🟢 | — | 少量樣本聲音複製與 TTS：1 分鐘聲音即可訓練 |
| [VibeVoice](https://github.com/microsoft/VibeVoice) 🏠 | 模型 | 58.0k | 🟢 | 📚 | 微軟長篇多人對話語音生成 |
| [VoxCPM](https://github.com/OpenBMB/VoxCPM) | 模型 | 44.9k | 🟢 | 📚 | VoxCPM2：不需 tokenizer 的多語 TTS，可設計聲音、擬真複製 |
| [ChatTTS](https://github.com/2noise/ChatTTS) 🏠 | 模型 | 40.2k | 🟡 | 📚 | 日常對話語音生成模型（中英） |
| [Fish Speech / OpenAudio](https://github.com/fishaudio/fish-speech) 🏠 | 模型 | 34.4k | 🟠¹ | 📚 | 開源多語言 TTS，零樣本聲音複製 |
| [Chatterbox](https://github.com/resemble-ai/chatterbox) 🏠 | 模型 | 29.3k | 🟢 | 📚 | Resemble AI 開源 TTS，可控情緒、零樣本複製 |
| [IndexTTS](https://github.com/index-tts/index-tts) 🏠 | 模型 | 25.7k | 🟠¹ | ⌨️ | bilibili 工業級可控零樣本 TTS |
| [CosyVoice](https://github.com/QwenAudio/CosyVoice) 🏠 | 模型 | 25.0k | 🟢 | 📚 | 多語言語音生成模型（推論、訓練、部署一條龍） |
| [ebook2audiobook](https://github.com/DrewThomasson/ebook2audiobook) | 應用程式 | 21.0k | 🟢 | 📚 | 把電子書轉成有聲書，支援多種 TTS 引擎與聲音複製 |
| [VideoLingo](https://github.com/Huanshere/VideoLingo) 🏠 | 應用程式 | 19.9k | 🟢 | — | 字幕切分、翻譯、對齊甚至配音，一鍵完成 |
| [Dia](https://github.com/nari-labs/dia) 🏠 👀 | 模型 | 19.4k | 🟢 | 📚 | 一次生成多人對話的 1.6B TTS |
| [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) | 函式庫 | 17.0k | 🟢 | 📚 | 用 ONNX 在本機與行動裝置跑語音辨識、TTS、說話者分離、降噪與 VAD |
| [F5-TTS](https://github.com/SWivid/F5-TTS) 🏠 | 模型 | 15.8k | 🟢 | ⌨️ | Flow matching TTS，零樣本複製、推論快 |
| [Kokoro](https://github.com/hexgrad/kokoro) 🏠 👀 | 模型 | 11.1k | 🟢 | 📚 | 8200 萬參數的小型開放權重 TTS，快又好 |
| [higgs-audio](https://github.com/boson-ai/higgs-audio) | 模型 | 8.4k | 🟢 | 📚 | Boson AI 的文字—音訊基礎模型（表現力強的 TTS） |
| [Piper](https://github.com/OHF-Voice/piper1-gpl) 🏠 | CLI | 6.8k | 🟡 | ⌨️📚 | 可在 CPU／樹莓派執行的快速本機 TTS |
| [neutts](https://github.com/neuphonic/neutts) | 模型 | 6.7k | ⚪ | 📚 | Neuphonic 的裝置端 TTS 模型 |
| [audio.cpp](https://github.com/0xShug0/audio.cpp) | 框架 | 5.2k | 🟢 | ⌨️📚 | 純 C++／ggml 打造的多合一音訊模型推論引擎，支援多種 TTS、聲音複製、ASR 與多模型組合 |
| [RealtimeTTS](https://github.com/KoljaB/RealtimeTTS) | 函式庫 | 4.1k | 🟢 | 📚 | 即時把文字轉成語音的函式庫 |
| [VieNeu-TTS](https://github.com/pnnbao97/VieNeu-TTS) | 模型 | 4.1k | 🟢 | 📚 | 越南語 TTS，可即時複製聲音，CPU 即時推論、48kHz |
| [yovoice](https://github.com/leemysw/yovoice) | 應用程式 | 2.7k | 🟢 | 🤖 | 開源本機 AI 音訊與音樂工作室（macOS、Windows）：TTS、聲音複製、含歌詞歌曲與多軌配樂 |
| [Coqui TTS (idiap fork)](https://github.com/idiap/coqui-ai-TTS) 🏠 | 函式庫 | 2.4k | 🟡 | ⌨️📚 | 深度學習 TTS 工具包（含 XTTS），持續維護的分支 |
| [breeze-tts](https://github.com/breezeblue-ai/breeze-tts) | 模型 | 2.1k | 🟢 | 📚 | Breeze TTS 2 官方 PyTorch 推論碼 |
| [Breeze-TTS-2.cpp](https://github.com/HoppouAI/Breeze-TTS-2.cpp) | CLI | 243 | 🟢 | ⌨️📚 | 免 Python 的 Breeze TTS 2 純 C++ GGUF 推論引擎（英中雙語、支援聲音設計與複製），透過 Vulkan 跑各家顯卡 |
| [Reverb-TTS](https://github.com/software-mansion-labs/Reverb-TTS) | 模型 | 138 | 🟠¹ | 📚 | 輕量 297M TTS，用 3–10 秒語音即可 zero-shot 複製聲音，支援 7 種語言，為邊緣裝置最佳化（程式 Apache-2.0，權重 CC BY-NC 4.0） |
| [Glassvoice](https://github.com/nicholaslocascio/glassvoice) | 模型 | 83 | 🟢 | 📚 | 用 3D 解剖級聲道物理模擬發聲的 TTS，由肌肉與 350 萬參數神經運動網路驅動，可在瀏覽器以 WebAssembly 本機執行 |
| [breeze-tts-zhtw](https://github.com/romanticamaj/breeze-tts-zhtw) 🏠 | 應用程式 | 5 | 🟢 | — | 繁中版 Breeze TTS 2：聲音複製網頁介面、繁→簡、自動轉錄參考音、Docker（Gary 製作） |
| [BlueMagpie-TTS V2 (藍鵲)](https://github.com/OpenFormosa/BlueMagpie-TTS-v2) | 模型 | 4 | 🟢 | ⌨️📚 | OpenFormosa 藍鵲 V2：會說台語、台灣華語與中英夾雜的開源 TTS，讀音（台羅）、秒數、停頓與重音都可直接寫在文字裡 |
| [taiwanese-hokkien-tts](https://github.com/terry990824-arch/taiwanese-hokkien-tts) | 模型 | 0 | 🟠 | 📚 | 實驗性第一版臺灣台語 TTS：以 GPT-SoVITS 為骨幹，加上台語文字前端（程式 MIT，釋出權重 CC BY-SA 4.0） |

<a id="task-voice-clone"></a>
#### 聲音複製

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS) 🏠 | 模型 | 65.5k | 🟢 | — | 少量樣本聲音複製與 TTS：1 分鐘聲音即可訓練 |
| [OpenVoice](https://github.com/myshell-ai/OpenVoice) 🏠 👀 | 模型 | 38.5k | 🟢 | 📚 | 即時聲音複製，跨語言音色轉移 |
| [Fish Speech / OpenAudio](https://github.com/fishaudio/fish-speech) 🏠 | 模型 | 34.4k | 🟠¹ | 📚 | 開源多語言 TTS，零樣本聲音複製 |
| [Chatterbox](https://github.com/resemble-ai/chatterbox) 🏠 | 模型 | 29.3k | 🟢 | 📚 | Resemble AI 開源 TTS，可控情緒、零樣本複製 |
| [IndexTTS](https://github.com/index-tts/index-tts) 🏠 | 模型 | 25.7k | 🟠¹ | ⌨️ | bilibili 工業級可控零樣本 TTS |
| [CosyVoice](https://github.com/QwenAudio/CosyVoice) 🏠 | 模型 | 25.0k | 🟢 | 📚 | 多語言語音生成模型（推論、訓練、部署一條龍） |
| [OmniVoice](https://github.com/k2-fsa/OmniVoice) | 模型 | 18.9k | 🟢 | 📚 | 高品質聲音複製 TTS，支援 600 多種語言 |
| [F5-TTS](https://github.com/SWivid/F5-TTS) 🏠 | 模型 | 15.8k | 🟢 | ⌨️ | Flow matching TTS，零樣本複製、推論快 |
| [audio.cpp](https://github.com/0xShug0/audio.cpp) | 框架 | 5.2k | 🟢 | ⌨️📚 | 純 C++／ggml 打造的多合一音訊模型推論引擎，支援多種 TTS、聲音複製、ASR 與多模型組合 |
| [Coqui TTS (idiap fork)](https://github.com/idiap/coqui-ai-TTS) 🏠 | 函式庫 | 2.4k | 🟡 | ⌨️📚 | 深度學習 TTS 工具包（含 XTTS），持續維護的分支 |
| [HachiMic](https://github.com/Hajimi0721owo/HachiMic) | 應用程式 | 379 | 🟢 | ⌨️ | 給 AI agent 用的本地聲音工作室：音色複製、逐句配音與即時語音對話（Mac MLX／Windows CUDA），附網頁介面與 agent 指令列 |
| [Breeze-TTS-2.cpp](https://github.com/HoppouAI/Breeze-TTS-2.cpp) | CLI | 243 | 🟢 | ⌨️📚 | 免 Python 的 Breeze TTS 2 純 C++ GGUF 推論引擎（英中雙語、支援聲音設計與複製），透過 Vulkan 跑各家顯卡 |
| [Reverb-TTS](https://github.com/software-mansion-labs/Reverb-TTS) | 模型 | 138 | 🟠¹ | 📚 | 輕量 297M TTS，用 3–10 秒語音即可 zero-shot 複製聲音，支援 7 種語言，為邊緣裝置最佳化（程式 Apache-2.0，權重 CC BY-NC 4.0） |
| [Voice Studio](https://github.com/nasa8x/voice-studio) | 應用程式 | 115 | 🟢 | 🔌📚 | 本地優先的開源 ElevenLabs 替代品：聲音複製、文字設計角色聲線、影片配音、有聲書、長音檔轉錄，附 OpenAI 相容 REST API 與原生 MCP server |

<a id="task-voice-conversion"></a>
#### 變聲（說話／歌聲）

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [RVC WebUI](https://github.com/RVC-Project/Retrieval-based-Voice-Conversion-WebUI) 🏠 | 應用程式 | 39.8k | 🟢 | — | 檢索式變聲：約 10 分鐘資料即可訓練聲音模型 |
| [Applio](https://github.com/IAHispano/Applio) | 應用程式 | 4.3k | 🟢 | — | 簡單好用、高品質的變聲（聲音轉換）工具 |

<a id="task-voice-dialogue"></a>
#### 多人對話／Podcast

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [VibeVoice](https://github.com/microsoft/VibeVoice) 🏠 | 模型 | 58.0k | 🟢 | 📚 | 微軟長篇多人對話語音生成 |
| [ChatTTS](https://github.com/2noise/ChatTTS) 🏠 | 模型 | 40.2k | 🟡 | 📚 | 日常對話語音生成模型（中英） |
| [Dia](https://github.com/nari-labs/dia) 🏠 👀 | 模型 | 19.4k | 🟢 | 📚 | 一次生成多人對話的 1.6B TTS |
| [LiquidLilly-stack](https://github.com/mahiatlinux/LiquidLilly-stack) | 框架 | 209 | 🟢 | 📚 | 本機全雙工語音通話 stack（LiquidLilly）：可中途插話、邊聽邊說；含瀏覽器用戶端、推論與 INT8 量化程式（v1 仍屬實驗性） |

<a id="task-voice-agent"></a>
#### 即時語音 agent

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [LiveKit Agents](https://github.com/livekit/agents) | 框架 | 16.1k | 🟢 | 📚 | 打造即時語音 AI agent 的框架（LiveKit） |
| [ten-framework](https://github.com/TEN-framework/ten-framework) | 框架 | 11.3k | ⚪ | 📚 | 開源的對話式語音 AI agent 框架 |
| [Luna-Translator](https://github.com/VUILabsAI/Luna-Translator) | 應用程式 | 8.7k | 🟢 | 📚 | 即時語音對語音同步口譯（小月翻譯） |
| [qwen-audio-agent](https://github.com/QwenAudio/qwen-audio-agent) | 框架 | 3.5k | 🟢 | 📚 | 讓 agent 持續說話、工作的即時語音執行環境（Qwen） |
| [parlor](https://github.com/fikrikarim/parlor) | 應用程式 | 2.1k | 🟢 | — | 裝置端、即時的多模態 AI，功能類似 GPT 即時語音 |
| [Haru](https://github.com/higurashi-ai/Haru) | 模型 | 1.5k | 🟢 | 📚 | Haru-4B：低延遲、多語言的全雙工語音對話基礎模型（133ms 一幀） |
| [AmphionLive](https://github.com/AmphionTeam/AmphionLive) | 框架 | 531 | 🟢 | ⌨️📚 | 開源全雙工語音互動 agent（含模型與 harness），可邊講話邊呼叫工具，直接接 Claude Code／Codex CLI／Pi |

<a id="task-captions-asr"></a>
### 語音辨識

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [Whisper](https://github.com/openai/whisper) | 模型 | 116.5k | 🟢 | ⌨️📚 | 語音辨識（可輸出逐字時間軸） |
| [whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 函式庫 | 56.6k | 🟢 | 📚 | OpenAI Whisper 的 C/C++ 移植版，不需 GPU 也能在本機跑 |
| [Handy](https://github.com/cjpais/Handy) | 應用程式 | 44.1k | 🟢 | — | 免費、開源、可擴充、完全離線的語音轉文字 app |
| [faster-whisper](https://github.com/SYSTRAN/faster-whisper) 🏠 | 函式庫 | 27.9k | 🟢 | 📚 | 以 CTranslate2 重寫的 Whisper，更快、更省記憶體 |
| [WhisperX](https://github.com/m-bain/whisperX) 🏠 | CLI | 27.2k | 🟢 | ⌨️📚 | 語音辨識＋逐字時間軸＋說話者分離 |
| [Buzz](https://github.com/chidiwilliams/buzz) 🏠 | 應用程式 | 23.7k | 🟢 | — | 離線桌面版語音轉文字與翻譯（Whisper） |
| [FunASR](https://github.com/modelscope/FunASR) | 框架 | 21.5k | 🟢 | 🔌 | 阿里達摩院的開源語音辨識工具包：串流 ASR、VAD、標點、說話者分離 |
| [VideoCaptioner 卡卡字幕助手](https://github.com/WEIFENG2333/VideoCaptioner) 🏠 | 應用程式 | 16.9k | 🟡 | 🤖 | 以 LLM 做字幕：辨識、斷句、校正、翻譯、燒錄 |
| [FluidVoice](https://github.com/altic-dev/FluidVoice) | 應用程式 | 13.9k | 🟡 | — | macOS 聽寫 app，裝置端語音辨識加自訂 AI 潤飾 |
| [Hex](https://github.com/anomalyco/hex) | 應用程式 | 12.2k | 🟢 | — | 跨平台本機語音輸入工具（按住快捷鍵說話即貼上），介面支援繁體中文 |
| [AutoCut](https://github.com/mli/autocut) 🏠 | CLI | 7.9k | 🟢 | ⌨️ | 用文字編輯器剪影片（改逐字稿＝剪片） |
| [Cicada (知了)](https://github.com/wquguru/cicada) | 應用程式 | 4.9k | 🟢 | — | 知了 Cicada：直接監聽系統音訊，替任何會議或直播提供即時雙語字幕、同步口譯與 AI 會議紀要 |
| [flycut-caption](https://github.com/x007xyz/flycut-caption) | 函式庫 | 1.8k | ⚪ | 📚 | 完整的影片字幕編輯 React 元件，內建 AI 語音辨識與視覺化編輯 |
| [Fun-ASR](https://github.com/QwenAudio/Fun-ASR) | 模型 | 1.6k | 🟢 | 📚 | Fun-ASR 語音辨識模型，原生支援 Hugging Face Transformers，也能用 FunASR、vLLM、llama.cpp 部署 |
| [FireRedASR2S](https://github.com/FireRedTeam/FireRedASR2S) | 模型 | 764 | 🟢 | 📚 | 工業級一體化語音辨識系統：ASR、VAD、語言辨識與標點；支援普通話與 20 多種方言、英文與中英夾雜 |
| [Taiwan Tongues ASR CE](https://github.com/adi-gov-tw/Taiwan-Tongues-ASR-CE) | 模型 | 128 | 🟢 | 📚 | 台灣多元語言開源語音辨識：國語、台語、客語與英語，附訓練／微調流程與離線、即時 API 服務 |
| [BlackBear-ASR (黑熊)](https://github.com/OpenFormosa/blackbear-asr) | 模型 | 45 | 🟢 | ⌨️📚 | OpenFormosa 黑熊 ASR：單一模型同時聽得懂台灣華語與台語的開源串流語音辨識 |
| [ListenMiao](https://github.com/Scorpio-meow/ListenMiao) | 應用程式 | 5 | 🟢 | 🤖🔌⌨️ | 用 Breeze ASR 25／26 在本機把錄音與影片轉成字幕，支援台灣華語、中英夾雜與台語，附講者分離、SRT 匯出、MCP 與 Agent Skill |
| [Breeze ASR 25](https://huggingface.co/MediaTek-Research/Breeze-ASR-25) 🏠 | 模型 | 🤗 | 🟢 | 📚 | 聯發科創新基地的語音辨識模型（Whisper large-v2 微調，強化台灣華語與中英夾雜） |
| [asr-crosscheck](https://github.com/romanticamaj/asr-crosscheck) 🏠 | CLI | 0 | 🟢 | ⌨️ | 單次 ASR 搞不定的錄音，用多個模型交叉轉錄，只標出需要人工檢查的片段 |
| [haoji](https://github.com/romanticamaj/haoji) 🏠 | 應用程式 | 0 | 🟢 | — | 好記：免帳號的繁中會議錄音 app（iOS／Android）＋自架 GPU 後端（Breeze ASR、pyannote、Ollama） |

<a id="task-captions-word-timing"></a>
### 逐字時間軸

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [Whisper](https://github.com/openai/whisper) | 模型 | 116.5k | 🟢 | ⌨️📚 | 語音辨識（可輸出逐字時間軸） |
| [WhisperX](https://github.com/m-bain/whisperX) 🏠 | CLI | 27.2k | 🟢 | ⌨️📚 | 語音辨識＋逐字時間軸＋說話者分離 |

<a id="task-audio-denoise"></a>
### 降噪／人聲增強

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [DeepFilterNet](https://github.com/Rikorose/DeepFilterNet) 🏠 | 模型 | 5.3k | 🟢 | ⌨️📚 | 即時降噪（deep filtering） |
| [Inworld Voice Isolator](https://github.com/inworld-ai/voice-isolator) | 模型 | 744 | 🟢 | 📚 | Apache-2.0 授權的 48kHz 人聲分離模型（64M 離線版／58M 即時版），可從噪音與混音中抽出乾淨人聲 |
| [openaudiofix](https://github.com/romanticamaj/openaudiofix) 🏠 | 應用程式 | 0 | 🟢 | — | 在自己電腦修復受損錄音：重建削波峰值、補斷訊、降噪、只留人聲；未修的樣本位元級不變 |

<a id="task-meta"></a>
### 其他清單

<a id="task-meta-collection"></a>
#### 其他精選清單

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [awesome-ai-voice](https://github.com/wildminder/awesome-ai-voice) | 清單 | 595 | 🟢 | — | 開源 TTS、聲音複製與音樂生成模型清單 |

<a id="by-stage"></a>
## 依製作階段

| 階段 | 工具 |
|---|---|
| 合成 | [GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS) · [VibeVoice](https://github.com/microsoft/VibeVoice) · [ChatTTS](https://github.com/2noise/ChatTTS) · [Fish Speech / OpenAudio](https://github.com/fishaudio/fish-speech) · [Chatterbox](https://github.com/resemble-ai/chatterbox) · [IndexTTS](https://github.com/index-tts/index-tts) · [CosyVoice](https://github.com/QwenAudio/CosyVoice) · [Dia](https://github.com/nari-labs/dia) · [F5-TTS](https://github.com/SWivid/F5-TTS) · [Kokoro](https://github.com/hexgrad/kokoro) · [Piper](https://github.com/OHF-Voice/piper1-gpl) · [Coqui TTS (idiap fork)](https://github.com/idiap/coqui-ai-TTS) |
| 轉換與複製 | [GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS) · [RVC WebUI](https://github.com/RVC-Project/Retrieval-based-Voice-Conversion-WebUI) · [OpenVoice](https://github.com/myshell-ai/OpenVoice) |

<a id="watch"></a>
## 觀察中與已淘汰

| 工具 | 狀態 | 原因 |
|---|---|---|
| [Bark](https://github.com/suno-ai/bark) | ⛔ deprecated | no push for 861 days |
| [Dia](https://github.com/nari-labs/dia) | 👀 watch | no push for 404 days |
| [Kokoro](https://github.com/hexgrad/kokoro) | 👀 watch | no push for 509 days |
| [OpenVoice](https://github.com/myshell-ai/OpenVoice) | 👀 watch | no push for 618 days |

<a id="legend"></a>
## 圖例

- **Agent：** 🤖 附 agent skill · 🔌 MCP 伺服器 · ⌨️ 指令列 · 📚 函式庫／API · 🧩 外掛設定檔（Claude／Codex／Cursor）
- **授權：** 🟢 寬鬆授權／公眾領域 · 🟡 Copyleft（GPL／AGPL／MPL） · 🟠 自訂授權：原始碼可見、模型授權或混合，請讀條款 · ⚪ 未標示 · ¹ 商用有條件
- **狀態：** 👀 觀察中 · 💤 超過 12 個月沒更新 · 🗄️ 已封存 · ⛔ 已淘汰（保留參考）
- **策展評語：** 🏛 官方出品 · 🎯 有獨特價值 · ⚖️ 邊緣（與基礎模型能力重疊）
- 🏠 清單維護者 Gary Hsieh 自己做的 · ⭐ GitHub 星數，每週更新 · 🤗 放在 Hugging Face

<a id="agents"></a>
## 給 AI agent 用

整份清單就是一個 JSON 檔，直接給 agent 讀，不用爬這個頁面。

```bash
curl -sL https://raw.githubusercontent.com/romanticamaj/awesome-voice-toolkit/main/data/tools.json | jq '.tools[] | select(.tasks[] == "voice.tts") | {name, url, install, agent_score}'
```

Schema: [`schema/v3/tools.schema.json`](https://github.com/romanticamaj/awesome-hub-gh/blob/main/schema/v3/tools.schema.json) · 每筆資料的 `tasks`、`interfaces`、`license.class`、`agent`、`usage` 都是固定欄位。

<a id="contributing"></a>
## 參與貢獻

想推薦新工具？到 hub repo 開一個 [**New tool** issue](https://github.com/romanticamaj/awesome-hub-gh/issues/new?template=new-tool.yml)（清單選 `voice`）。機器人會排進佇列，每一筆新增與移除都由真人在每週審核時決定，詳見 [GOVERNANCE.md](https://github.com/romanticamaj/awesome-hub-gh/blob/main/GOVERNANCE.md) 與 [CONTRIBUTING.md](https://github.com/romanticamaj/awesome-hub-gh/blob/main/CONTRIBUTING.md)。

## 授權

清單資料與文字採 [CC0-1.0](LICENSE)。各專案有自己的授權，使用前請自行確認。

<sub>Generated by `scripts/generate.py` from `data/` on 2026-12-28. Do not edit by hand.</sub>
