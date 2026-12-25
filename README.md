# awterm

**The terminal that knows what your AI/ML work is doing**, and catches problems before they cost you time or GPU
money. For Mac, Linux and Windows (through WSL). Small, private, and nothing to set up.

![The awterm Mac app: a training run in the terminal, its loss picked up as it prints, and the side panel with the loaded local model and the last two runs, one of them marked loss NaN](docs/images/app-run.png)

*A training run in the Mac app: awterm reads the loss from what your script already prints (no code changes), the
status line shows the folder, memory, GPU and loaded model, and the side panel keeps your runs.*

Use it as your everyday terminal: your own shell, prompt, aliases and tools keep working. On top of that, awterm
understands AI and ML work, so you don't need a separate monitor, run tracker, cost dashboard or error search for it.
It is for anyone building with AI: a beginner running a first local model, a developer calling AI APIs, or someone
fine-tuning on rented GPUs. awterm never picks a model for you: it tells you what fits and what runs, and you choose.

This repository holds the downloads, the changelog and the place to report problems. awterm is free to use; see
[LICENSE](LICENSE).

**Install** on a Mac or Linux (details, Windows and checking a download by hand: [Install](#install)):

```
curl -fsSL https://github.com/aishwaryawambule/awterm-releases/releases/latest/download/install.sh | sh
```

Then open awterm (the Mac app, or type `awterm` in any terminal) and see [First run](#first-run).

## It catches problems while they happen

![A run whose loss becomes NaN at step 40: awterm prints a line under it at once, saying the numbers broke and to lower the learning rate or use bf16/fp32, and the run summary says ok, loss NaN](docs/images/nan-caught.png)

*The loss turned NaN at step 40. awterm said so on the spot, with the usual cause and fix, instead of letting the run
look fine to the end.*

Type `run` in front of any training command (`run python3 train.py`), or nothing at all: `torchrun`,
`accelerate launch`, `mlx_lm.lora` and `python train*.py` are tracked by themselves, and so is any command once it
prints loss lines. awterm reads Hugging Face Trainer, Keras, Lightning, MLX-LM, nanoGPT and plain `print` output. While
a run is going it keeps the computer awake, and it tells you when something needs you, with this computer's own
notification:

<!-- check: run python3 train.py --lr 1e-3 | exit 0 | The loss became NaN | python3 train.py --lr 1e-3 -->
```
The loss became NaN                       python3 train.py --lr 1e-3 · training has gone wrong: lower the learning rate, or use bf16/fp32
Training finished, but the loss broke     python3 train.py --lr 1e-3 · took 3s · loss NaN
```

| sent when | |
|---|---|
| a run finishes (how long it took, its last loss), or stops with an error (out of memory said as such) | `done`, `failed` |
| the loss becomes NaN, or a run prints nothing for 10 minutes | `nan`, `stall` |
| a box run reaches 80% of its dollar cap, or the cap | `cap` |
| any command takes over a minute | `long` |

`notify` shows what is on, `notify test` sends one, `notify off` stops them, and `notify webhook <address>` also posts
to a Slack or Discord channel (or any web address), so it reaches your phone.

## Your runs, side by side

![show for a finished run: its command and folder, a loss chart falling from 1.591 to 0.4153, sparklines for lr, loss, epoch and val_loss, and the lowest val_loss](docs/images/show.png)

*`show` draws the loss of any run, with its settings and the end of its log.*

![compare for the two runs: the setting that differs (--lr 3e-4 against 1e-3), their results with the best marked, both loss curves, and a note that the second run's loss became NaN](docs/images/compare.png)

*`compare` puts 2 to 4 runs side by side: what differs, which did best, and which broke.*

| command | what it does |
|---|---|
| `runs` | Every run with its status, time, last loss and a loss sparkline |
| `show` | The last run (or `show <run id>`, `show -2` for the one before): chart, numbers, end of the log |
| `compare` | The last two runs (or `compare <id> <id>…`) |
| `tune plan <data> <base>` | A guided LoRA fine-tune: checks the Python setup, the data and the memory, and writes a settings file you can edit; it runs nothing. `tune start` runs it as a tracked run |
| `exam <file> [model…]` | Asks a model your own questions and gives a score, PASS/FAIL, speed and cost. `exam new <file>` starts a question file |

In terminals that show pictures (iTerm2, WezTerm, kitty, Ghostty, Windows Terminal and others), `show` and `compare`
draw real charts, and `view <file>` shows a picture.

## Your data, before you train on it

![check on a reviews dataset: 119 rows, one broken line, one empty text, two exact duplicates, the same text with two labels, AI-boilerplate text, a possible email and phone number shown masked, a cleaned copy written, and a numbered list of what to do next](docs/images/check.png)

*`check` finds what would quietly spoil a fine-tune, in one pass, and never shows private data in full.*

`check train.jsonl` reads chat (`messages`), ShareGPT, prompt/completion, instruction, text and CSV files.
`check train.jsonl test.jsonl` also finds test rows copied from train. `--max-tokens 4096` counts rows that are too
long, and `--fix-out clean.jsonl` writes a cleaned copy (it never changes your file).

## Models: what fits, what runs

![fit for an 8B model at 4-bit (fits, 6.1G of a 16G GPU budget) and a 70B model at 32k context (won't fit, and the size that would), then models listing two local models with size and fit, then bench measuring 42 tokens a second](docs/images/fit-models.png)

*Before you download 40 GB: `fit` says whether a model fits this computer's memory, `models` lists what you have, and
`bench` measures the real speed here. No model is recommended: you choose.*

| command | what it does |
|---|---|
| `fit 14b q4` | Will a model of that size fit, with its context? Also `fit 70b q4 32k`, or a name such as `fit alpha:8b` |
| `get <model>` | Checks that it fits (memory and disk), then downloads it from the Ollama library, Hugging Face, ModelScope, Kaggle, NGC, GitHub releases, S3, Google Cloud, Azure, Civitai or a link. `--on <box>` downloads onto a GPU box |
| `models` | Every model on disk (Ollama, the Hugging Face cache, LM Studio, GGUF files), with size and fit |
| `chat`, `? <question>` | Talk to a local model through Ollama: free, and nothing leaves your computer. If an answer has a command in it, awterm checks it and asks before running it |
| `bench [model]` | Real tokens per second on this computer, with history kept |
| `try "<prompt>" <model> <model>…` | One prompt on several models side by side, local and cloud (OpenAI, Anthropic, Gemini with your own keys), with cost and time |
| `server [port]` | Checks a model server you run (llama.cpp, Ollama, vLLM, anything OpenAI-style): up, models, room, speed |
| `awtop` | Your self-hosted LLM stack live: model servers, GPU, your app, services and load tests. `awtop --demo` tries it on made-up data |
| `api` | Spend, errors and rate limits of the OpenAI, Anthropic and Gemini calls your programs make, recorded with no code changes; `api budget 5` sets a daily budget |

## GPU boxes, and what they cost

![boxes listing two rented boxes: gpu-a100 up with 2 GPUs at 96%, step 1200 and loss 0.8123, a hot GPU and an almost full disk, running 10 hours, $18.90 so far; gpu-l4 up with no NVIDIA GPU, running 2 hours, $1.40 so far](docs/images/boxes.png)

*`boxes` watches the GPU computers you rent or run, over your own ssh: GPUs, training, problems and the cost so far.*

![train on a box with a $1.00 cap at $2.40 an hour: the plan, the run followed here with step, loss and money, a warning at 80%, the stop at the cap, the box asked to shut down and then no longer answering](docs/images/train-cap.png)

*`train` starts a run on a box with a dollar cap. A guard on the box itself stops it at the cap (even if your laptop
sleeps) and, if you ask, switches the box off.*

| command | what it does |
|---|---|
| `boxes add gpu1 ubuntu@gpu1.example.com --price 1.89` | Adds a box (`-p` port, `-i` key, `--log` a training log to follow) |
| `boxes`, `boxes gpu1` | Every box on one line, or one in detail: each GPU, model servers, training, disks, cost |
| `train gpu1 "python train.py" --cap 20 --off-when-done` | Shows the plan, asks `yes`, starts it on the box and follows it here. `train status`, `train follow gpu1`, `train stop gpu1` |
| `send gpu1 data/ train.py`, `fetch gpu1 out/` | Copies files there and back (checks size and free disk first) |
| `notebook gpu1` | Jupyter on the box, opened here through an ssh tunnel |

awterm keeps no passwords or cloud keys: it uses your own ssh setup, and never changes anything on a box unless you
start a `train` there.

## Help when something breaks

![python3 eval.py fails with KeyError 'validation'; why says the error isn't in awterm's list, asks the local model, shows its answer, checks the suggested command (it exists) and asks before running it](docs/images/why-checked.png)

*After a failure, type `why`. awterm explains it from its own list of AI/ML errors, or asks your local model. A command
the model suggests is checked first (is the program here, is its subcommand real?), and nothing runs without your yes.*

Known errors (out of GPU memory, CUDA, missing packages, gated models, a wrong venv, ssh and many more) get a one-line
explanation under the error at once, with no model needed.

| command | what it does |
|---|---|
| `why` | The last failure explained in full, with a fix to run (asks first) |
| `doctor` | Checks Python, PyTorch and your GPU, Ollama, disk and keys, and says what to fix. `doctor python` goes deep on this project's Python |
| `space` | Which models, caches, checkpoints and environments fill the disk; `space clean <name>` shows exactly what it would delete and asks first |
| `notebook` | Jupyter from this project's own Python (its `.venv`), started or reused |
| `env` | Python, torch, GPU support, mlx, transformers and other versions |

## Safety

![guard stops curl piped into sh and asks first (not run); scan flags a downloaded .pt model file as dangerous because loading it would run a shell command](docs/images/guard-scan.png)

*`guard` checks every command before it runs and asks first for the risky ones; `scan` looks inside model files for
code that runs when they are loaded.*

| command | what it does |
|---|---|
| `guard` | On from the start: download-and-run (`curl … \| sh`), `trust_remote_code`, look-alike pip packages, servers opened to the network and keys typed in commands ask first. `guard off` turns it off |
| `scan <file or folder>` | Model files (`.pt`, `.bin`, `.pkl`, `.ckpt`): code hidden in pickles. Datasets and prompts: hidden Unicode and prompt injection |
| `audit` | AI servers open to the network, leaked API keys, key files others can read, `.env` files in git |
| `keys` | API keys kept in the Keychain (or your keyring), given to programs you start in awterm; no `.env` files. `keys set OPENAI_API_KEY` |

Secrets are hidden in saved run logs and in notifications, and text from a model, a server or a file can never act on
your terminal.

## First run

The first time you open awterm, it shows a short welcome once: what works now, and what is optional. Nothing is
installed for you, and nothing pops up.

![The welcome: what works now with nothing to set up, the optional parts (a local model, API keys, notifications, the command line), then setup --check listing where each step is: Ollama installed but not running, no local model yet, notifications on, the awterm command on the PATH, no API keys](docs/images/first-run.png)

*Everything in the first line works at once. `setup --check` shows where each optional step is, and changes nothing.*

Type `setup` when you want the optional parts. It goes one short step at a time, each step says what it would do and
asks first, and Enter (or n) skips it. `setup <step>` runs one again:

| step | what it does |
|---|---|
| `setup ollama` | Finds [Ollama](https://ollama.com), which runs local models for free on this computer. Not installed: shows the official ways to get it (awterm never installs it), then `r` checks again. On WSL: Ollama for Windows first, and how this WSL reaches it (WSL 1 as it is, WSL 2 through mirrored networking or `OLLAMA_HOST`). Installed but stopped: offers to start it |
| `setup model` | Lists the models in the Ollama library that fit this computer, smallest first, with download size and a rough speed. Nothing is recommended: you pick one, type any name, or skip |
| `setup notifications` | Sends a test notification (on a Mac, the first one makes macOS ask whether to allow it) |
| `setup cli` | Puts the `awterm` command in `~/.local/bin` (the same as the Mac app's **awterm → Install Command Line Tool…**) |
| `setup keys` | Optional API keys for `try` on cloud models, typed hidden and kept in the Keychain or your keyring |

In the Mac app, **awterm → Set Up…** runs `setup` in the window. `doctor` shows the same list as `setup --check`.

<!-- check: setup --check | exit 0 | awterm setup  where each step is; nothing is changed | command line   awterm is on your PATH (~/.local/bin/awterm) | API keys       none (optional: for try on cloud models)  → setup keys -->
```
awterm setup  where each step is; nothing is changed
  ! Ollama         installed, not running  → setup ollama
  ! local model    none yet (Ollama first)  → setup model
  · notifications  on · macOS (Script Editor) · no test sent yet  → setup notifications
  ✓ command line   awterm is on your PATH (~/.local/bin/awterm)
  · API keys       none (optional: for try on cloud models)  → setup keys
```

## Everyday terminal

awterm runs your own shell (zsh or bash) with your own settings: `.venv` and conda stay active, and your aliases, completion, history and prompt work as usual. Every command you know works as before; awterm
only adds a status line before the prompt (folder, memory, GPU load, the loaded model, API spend) and its own commands.

| command | what it does |
|---|---|
| `help`, `help <command>` | Every command, or one in detail (also `<command> --help`) |
| `status`, `top` | Memory and GPU bars, loaded models and AI programs running; `top` is the live version |
| `status line off` | Hides the line before the prompt (`status line on` brings it back) |
| `hints off` | Turns off the one-line explanations under failed commands |
| `!<command>` | Runs a command without awterm watching it |
| `awterm <command>` | Reaches awterm's command when another program on your computer has the same name |

The Mac app adds the side panel, split panes, tabs and windows, search, themes and a drop-down terminal (Settings).
`awterm -c "<command>"` runs awterm commands from scripts: exit code 0 when it worked, 1 when it failed or found
nothing, 2 when the command itself was wrong.

## Install

**Mac and Linux, one command** (Mac: Apple silicon, macOS 13 or newer. Linux: x86_64 or arm64, including WSL):

```
curl -fsSL https://github.com/aishwaryawambule/awterm-releases/releases/latest/download/install.sh | sh
```

It downloads awterm from the latest release, checks the file's SHA-256 against the release's `SHA256SUMS`, and installs
it for you alone, without sudo:

- **Mac:** `awterm.app` goes in `~/Applications` (add `--system` for `/Applications`), and the `awterm` command in
  `~/.local/bin` links to the app.
- **Linux:** the `awterm` command goes in `~/.local/bin`.

If `~/.local/bin` isn't on your PATH, the installer says which line to add to which file; with `--add-to-path` it adds
the line itself. Run the same command again to update. The version you had is kept, and `--rollback` puts it back.
Other options: `--version 0.15.1`, `--dry-run` (shows what it would do, changes nothing) and `--help`. To pass options
through the pipe:

```
curl -fsSL https://github.com/aishwaryawambule/awterm-releases/releases/latest/download/install.sh | sh -s -- --version 0.15.1
```

To read the script before you run it:

```
curl -fsSLO https://github.com/aishwaryawambule/awterm-releases/releases/latest/download/install.sh
less install.sh
sh install.sh
```

### Or download from Releases

From the **[latest release](https://github.com/aishwaryawambule/awterm-releases/releases/latest)**:

| your computer | file |
|---|---|
| Mac with Apple silicon (M1 or newer), macOS 13+ | `awterm-<version>-macos-arm64.zip` |
| Linux, Intel or AMD (x86_64) | `awterm-<version>-linux-x86_64.tar.gz` |
| Linux, ARM (arm64) | `awterm-<version>-linux-arm64.tar.gz` |
| Windows 10 (build 19041+) or Windows 11 | `awterm-<version>-windows.zip` |

**Mac:** unzip it and drag `awterm.app` to Applications. The app is not notarized by Apple yet, so the first time you
open a downloaded copy, macOS may say it can't verify the developer. Go to **System Settings → Privacy & Security** and
click **Open Anyway** next to the message about awterm. (The one-command install doesn't meet this: files downloaded with
curl aren't marked as downloaded.) Then choose **awterm → Install Command Line Tool…** to get the `awterm` command in any
terminal.

**Linux:**

```
tar -xzf awterm-0.15.1-linux-x86_64.tar.gz      # or -linux-arm64; unpacks into awterm-0.15.1/
mkdir -p ~/.local/bin && mv awterm-0.15.1/awterm ~/.local/bin/
awterm
```

Make sure `~/.local/bin` is on your PATH.

### Check a download by hand

Download `SHA256SUMS` from the same release into the same folder, then:

```
shasum -a 256 -c --ignore-missing SHA256SUMS     # Mac
sha256sum -c --ignore-missing SHA256SUMS         # Linux
```

Each file you have should say `OK`. On Windows, `Get-FileHash awterm-0.15.1-windows.zip` in PowerShell prints the
SHA-256; compare it with that file's line in `SHA256SUMS`.

### Linux libraries

awterm needs libedit and libcurl, which most systems have. The installer checks, and when one is missing it prints the
line that installs it, for example:

```
sudo apt-get install -y libedit2 libcurl4      # Ubuntu, Debian
sudo dnf install -y libedit libcurl            # Fedora
```

The Linux builds need glibc 2.35 or newer: Ubuntu 22.04+, Debian 12+, Fedora 36+. Alpine (musl) isn't supported yet.

### Windows

awterm runs inside WSL (the Linux that comes with Windows) and opens as a tab in Windows Terminal. It needs Windows 10
build 19041 or newer, or Windows 11. In PowerShell:

```
Invoke-WebRequest -UseBasicParsing https://github.com/aishwaryawambule/awterm-releases/releases/latest/download/install.ps1 -OutFile install.ps1
powershell -ExecutionPolicy Bypass -File install.ps1
```

It downloads `awterm-<version>-windows.zip` from the same release, checks its SHA-256 against `SHA256SUMS`, installs
awterm inside WSL and adds an **awterm** profile to Windows Terminal, without changing your own Windows Terminal
settings. Options:

- `-InstallWsl` if WSL isn't set up yet. Windows asks to restart; open Ubuntu once, then run the script again.
- `-Version 0.15.1` for that version.
- `-Distro Ubuntu` to install into that WSL distro, when you have more than one.
- `-Rollback` puts back the version you had before the last update (an update keeps it as `~/.local/bin/awterm.old`
  inside WSL). Run it again to go forward.

Run the same script again to update. You can also download the zip, unzip it, and run the same `install.ps1` from inside
it.

If Windows says virtualization is not enabled (some older PCs and virtual machines), turn it on in the BIOS, or use WSL 1,
which doesn't need it: `wsl --set-default-version 1`, then run the script again. A native Windows version, without WSL,
comes later.

To remove awterm, run `uninstall.ps1` from the zip:

```
powershell -ExecutionPolicy Bypass -File uninstall.ps1
```

It removes the awterm profile from Windows Terminal, and awterm inside WSL with the copy kept from the last update. Your
data in `~/.awterm` is kept; add `-Purge` to remove it too (and `-Distro Ubuntu` for another distro).

## Uninstall

```
curl -fsSL https://github.com/aishwaryawambule/awterm-releases/releases/latest/download/install.sh | sh -s -- --uninstall
```

This removes the app, the `awterm` command and the copy kept from the last update. Your data in `~/.awterm` (runs, logs,
settings) is kept; add `--purge` to remove it too. On a Mac, API keys you saved stay in the Keychain: search for awterm in
Keychain Access to remove them.

On Windows, use `uninstall.ps1` from the zip instead ([Windows](#windows)).

## Privacy

awterm runs on your computer. There is no account, and it sends no usage data anywhere. It goes online only when you
ask it to:

- Error explanations come from a list built into awterm. For an error not on the list, `why` can ask your local model
  (through Ollama), as `?` and `chat` do, so those questions stay on your computer.
- When a program you run calls an AI API (OpenAI, Anthropic, Gemini), or you use `try`, the request goes to that company
  with your own key, as it would without awterm. awterm passes it on through a small relay on your own computer and
  records the cost and errors there, nowhere else.
- `get` downloads models from the source you name; `boxes`, `send`, `fetch` and `train` connect to your own machines over
  ssh; `notify` posts to a webhook only if you set one up.

Your data (runs, logs, settings) stays in `~/.awterm`. API keys are kept in the macOS Keychain, your Linux desktop
keyring, or a file only you can read.

## Problems and ideas

- Something wrong? [Open an issue](https://github.com/aishwaryawambule/awterm-releases/issues/new/choose) with what you
  typed, what happened and `awterm --version`.
- A security problem? Please don't open a public issue; see [SECURITY.md](SECURITY.md).
- What changed in each version: [CHANGELOG.md](CHANGELOG.md).
