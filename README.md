# awterm downloads

**The terminal for AI and ML work.** Use it as your everyday terminal on Mac, Linux or Windows: your own shell, prompt,
aliases and tools keep working. On top of that, awterm understands AI/ML work:

- **before you download a model:** will it fit your memory and disk? (`fit`, `get`)
- **while models run:** memory, GPU and the loaded model in the status line; checks for llama.cpp, Ollama, vLLM servers (`server`)
- **AI APIs:** spend, errors and rate limits for OpenAI, Anthropic and Gemini calls, recorded automatically (`api`)
- **training:** runs noticed from their output, loss tracked and charted, warnings for NaN, stalls and overfitting (`runs`, `show`)
- **data and fine-tuning:** training-data checks (`check`), a guided LoRA fine-tune (`tune`)
- **rented GPUs:** watch them over ssh (`boxes`), and train there with a dollar cap that stops the run (`train`)
- **testing models:** your own questions, a score and PASS/FAIL (`exam`)
- **when something breaks:** a plain-language line under known AI/ML errors, and `why` for the fix

Everything runs on your own computer; nothing is sent anywhere unless you ask.

This repository holds the downloads only. Get the latest from **[Releases](../../releases/latest)**.

| your computer | download |
|---|---|
| Mac (Apple Silicon, macOS 13+) | `awterm-<version>-macos-arm64.zip` |
| Windows 10 (build 19041+) or 11 | `awterm-<version>-windows.zip` |
| Linux, Intel/AMD (x86_64) | `awterm-<version>-linux-x86_64.tar.gz` |
| Linux, ARM (arm64) | `awterm-<version>-linux-arm64.tar.gz` |

## Install

**Mac.** Unzip, drag `awterm.app` to Applications and open it. The app is not yet notarized by Apple, so the first time macOS
refuses to open it: go to **System Settings → Privacy & Security** and click **Open Anyway**.
Then use **awterm → Install Command Line Tool…** to get the `awterm` command in any terminal.

**Windows.** Unzip, then in PowerShell, inside the unzipped `awterm` folder:

```
powershell -ExecutionPolicy Bypass -File install.ps1
```

Add `-InstallWsl` if WSL (Linux inside Windows) is not set up yet; Windows will ask to restart. awterm is installed inside WSL and an
**awterm** profile is added to Windows Terminal, without changing your own settings. If Windows says virtualization is not enabled,
turn it on in the BIOS, or use WSL 1, which does not need it: `wsl --set-default-version 1`, then run the script again.
To remove it: `uninstall.ps1` (your data in `~/.awterm` is kept).

**Linux** (Ubuntu 22.04+, Debian 12+):

```
sudo apt install libedit2 libcurl4
tar -xzf awterm-<version>-linux-x86_64.tar.gz     # or -linux-arm64
mkdir -p ~/.local/bin && mv awterm ~/.local/bin/
awterm
```

## First five minutes

Open awterm and type `help`. Good first commands: `status` (memory, GPU, loaded models), `fit 7b q4` (will a model fit?),
`doctor` (is your setup healthy?), and after any failed command, `why`.
