# AI 引擎與必要元件 1.0.0

此 Release **不是主程式 installer**；它是 Nic Player 翻譯（Qwen）功能所需的 llama.cpp 引擎元件。

- 主程式最新版：請下載 [最新版 Nic Player](https://github.com/nickyvan101/nic-player-ai/releases/latest)。
- 大型模型**不在這裡**：維持由 Hugging Face 官方來源下載，manifest 已指向官方固定 commit。
- 這些檔案的 SHA-256 與 Nic Player 的簽章 manifest 一致；App 首次使用 AI 時會自動下載、驗簽、解壓。

> 請尊重智慧財產權，僅供個人合法影音播放與備份使用。

## 內容

- `engine-llama-cpu-1.0.0.zip`
- `engine-llama-cuda-1.0.0.zip`

> 1.2.4 起，AI 字幕的語音辨識已改為 Cohere Transcribe 2：ASR 引擎（CrispASR）與模型（cstr GGUF）由簽章 manifest 直連官方來源（GitHub／Hugging Face），不在本 Release。舊的 Whisper 引擎與 Silero VAD 資產已移除。

## 授權文件

- 各引擎 zip 內含 `THIRD-PARTY-NOTICES.txt` 與 `licenses/`（MIT、Apache-2.0、LLVM Exception）。
- CUDA 版另含 NVIDIA CUDA runtime 與 Microsoft VC++ runtime；NVIDIA EULA 與 Microsoft 可散布元件聲明另以下列 assets 提供：
  - `NVIDIA-CUDA-EULA.txt`
  - `MICROSOFT-REDISTRIBUTABLES.txt`
- 完整第三方清單以 Nic Player 安裝後的 `docs/licenses/` 為準。

## 模型授權

- **Qwen3-4B-Instruct-2507（GGUF by Unsloth）**：Apache-2.0。

## 注意

- 這是 AI 元件，不是可獨立執行的應用程式。
- 請使用 Nic Player 的 AI 首次下載流程，不要手動覆蓋安裝目錄。
- CUDA 版需要相容的 NVIDIA 驅動。
