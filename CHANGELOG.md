# Changelog

## 0.15.3

- `train status`, `boxes` and the side panel say how long it is to the last step, when the training's output says which
  step it is on out of how many ("step 36/100", "iter: [36/100]", with or without epochs). If the cap comes first, `train
  status` says near which step it will stop the run. The pace is the run's own so far, so it can be a little late, not early.
- `train status` shows a progress bar as it stands on a screen, not every step of it in one long line.
- `boxes remove` takes the box's training records with it, and says when its last run may still be going there. Runs on
  boxes removed earlier are one line in `train status`; `train forget` clears them.
- `boxes list` and `boxes ls` do the same as `boxes`.
- Programs in awterm (a coding agent, say) no longer lose their connection for good after a short internet drop. The API
  relay marked itself bad after 3 calls that couldn't reach the provider, then ended at its next quiet moment, sometimes
  many minutes later, and nothing started it again until the next prompt. Now it stays up, and every window starts it again
  within seconds if it is gone, also while a program runs in front.
- A relay that is only slow to answer, on a very busy computer, is no longer replaced in the middle of its calls.
- `~/.awterm/api/relay.log` says when the relay started, and when and why it stopped.
- `api log` no longer shows HEAD calls as "broke mid-response".
- Mac app: programs are told that links can be clicked in awterm (`FORCE_HYPERLINK=1`, unless you set it yourself). A
  coding agent now shows a link as its name alone, not with the whole address after it, so its tables fit the window, and
  the address box it shows when you point at a link in a table no longer covers the name.

## 0.15.2

- Mac app: the side panel is redrawn only when something in it looks different. It was redrawn every 2 seconds, because
  the memory in use changes by some bytes all the time; the app now rests when you do.
- `install.sh` works where `SHELL` isn't set (a bare container, cron): it installed awterm, then ended with "SHELL:
  parameter not set" instead of saying how to put it on your PATH.

## 0.15.1

Fixes to how `boxes` and `train` describe your GPU computers.

- `boxes` and `boxes <name>` show the run awterm started on a box, whatever its program is called (`bash go.sh`,
  `python -m mypkg`), where they said nothing was running that looks like training.
- A box that refuses ssh is no longer said to be on: a rented box that was stopped or deleted looks the same, because the
  provider's shared address answers for it. For a box that can't be reached, `train` promises its guard only if it is on.
- `train status` says "reaches the cap in about …" where it said "stops in about …", which read like the finish time.

## 0.15.0

The first public release. It also holds everything from 0.14.1, which was not released on its own.

### Safety fixes

- Text that comes from a model, a server, a file name or a project name can no longer act on your terminal (move the
  cursor, change the title, hide text). Everything awterm prints from outside goes through one cleaner.
- **Run this?** shows exactly what will run, and only a fresh `y` typed after the question counts: a key pressed earlier
  never answers it.
- `get` never writes outside its download folder, whatever names the source gives its files.
- The risky-command guard catches download-and-run in all its usual forms (`curl … | sh`, `bash <(curl …)` and others)
  without flagging the same words in printed text, and still asks first for a broad `rm` inside `( )` or `$( )`.
- `keys` refuses key names that would change how programs run (`PATH`, `LD_PRELOAD`, `PS1` and the like).
- `send` never turns a mistyped file name into a new folder on the box.
- The API relay only accepts calls from your own user, and your own programs' settings win over awterm's.
- `why` explains a failure without ever running its code.
- A command suggested by your local model (in `why` or `?`) is checked before awterm offers to run it: the program must
  be installed and its subcommand must be in the program's own `--help`. A command with a blank to fill in
  (`YOUR_TOKEN`, `<name>`) is shown as "fill in … first", never offered to run, and a model's answer is labelled as
  not checked until it is.
  A command is called made-up only when awterm is sure: one a plugin could add (docker's cli-plugins, `git-<name>`
  or `kubectl-<name>` on PATH, gh extensions) or a hidden command is "not checked", with the reason.
- Secrets stay hidden in saved run logs and in notifications.

### Fixes

- Nothing hangs any more on a stuck Ollama, Python or ssh: `status`, `top`, `env` and `boxes` have time limits, and the
  line above the prompt waits at most about 200 ms (it shows the last known model, dimmed, instead).
- Ctrl-C stops `env`, `space`, `scan`, `exam` (mid-question), `boxes` and `why` cleanly, without false "not installed" lines.
- Commands exit 2 on wrong words and 1 on failure, so scripts can tell them apart; `scan` and `audit` exit 1 when they find something.
- `awterm -c` keeps pipes, `;`, `&&` and `||` after an awterm command, and awterm commands work anywhere in a shell line.
  A line that starts with `cd` or `export` does that first and keeps it for the next lines.
- The shell: `#` stays plain after a `?` question in zsh, bash reads the system bashrc once, continuation prompts count as
  busy, `?` lines aren't history-expanded, `~` in PATH works, and Ctrl-Z pauses `run`.
- Training: `run` notices stalls and low disk, and doesn't start a program that isn't there. A NaN loss is said plainly,
  a NaN run that recovered isn't called broken, and a broken run is never "best". Hugging Face's averaged `train_loss` is
  no longer shown as the last loss. Exact run ids win over partial matches; `show -0` and runs past -9 work.
- `check` reads past an unclosed CSV quote, accepts tool calls, says how to convert a UTF-16 file, and refuses the same file twice.
- `exam` reads files with a BOM, matches whole words for `contains`, and `exam compare` refuses one run twice.
- `tune` says a NaN run failed, quotes folder names, and never looks up a local path on the Hugging Face Hub.
- `boxes add` on an existing box changes only the options given; printed ssh lines carry `-p` and `-i`; a missing ssh
  program is said plainly instead of calling the box down.
- `train --off-when-done` says only what awterm knows ("asked the box to shut down"), and tells you to stop a rented
  container in the provider's console.
- A run paused with Ctrl-Z (or a computer asleep) isn't called stuck when it goes on.
- `train follow` no longer keeps trying forever when a box stops answering: once the run has ended on a box told to
  switch off, it says the box probably switched off as asked, with the last known state; otherwise it ends after 60
  checks in a row.
- A box marked never switch off (`--no-off`) isn't told to be switched off; after awterm stops a run at its cap, what
  the program prints while closing down isn't shown as a crash.
- `why` knows more errors: Modal tokens, the `hf` command that replaced `huggingface-cli`, torch built for another CUDA,
  pip or python missing on a Mac, and ssh key, host and connection errors.
- On Linux, the status line and `usage` no longer stop on long paths.
- `help` lines fit in 100 columns; `help <command>` shows one command; `view` leaves text files to vim.
- A local model's answer (`?`, `why`, `chat`) is shown without its markdown fence lines (```` ```bash ````); the code
  in them is shown as is.
- `models`: the "● loaded" mark stays on the loaded model's line; the table leaves room for it in the window's width.
- `show` writes the run's folder and log under your home as `~/…`, and a val_loss printed on `epoch N | val_loss`
  lines is placed at its epoch ("lowest val_loss 0.4753 at epoch 4", not "at step 4").
- `train`'s plan says a run may pass its cap by "less than a cent" where it said "at most about $0.00".
- Mac app: **New Window** (Cmd+N) always opens a window of its own, not a tab, also in full screen and when the Mac
  is set to prefer tabs; **New Tab** (Cmd+T) opens a tab, and Window → Merge All Windows still joins them.
- Mac app: the side panel types only at a prompt and clears the whole line first; the Ask field quotes your question; a
  new pane's shell starts in your home folder. **Install Command Line Tool** refuses temporary places (Downloads, a disk
  image) and reads your shell's own PATH.
- Windows (WSL 1): the install works (awterm is streamed out of the download instead of unpacked into its folder,
  which WSL 1's tar can't do), and an interactive `run` returns to the prompt when the program ends.
- Windows: `install.ps1 -Rollback` and `uninstall.ps1 -Purge` work, an update keeps the version before it, and an
  option a script doesn't have is refused with nothing changed. Uninstalling also stops the API relay that awterm
  started. The Windows Terminal tab stays titled awterm, with the app's icon, and unpacking shows no slow progress bar.
- After `install.ps1 -Rollback`, awterm says to run `install.ps1 -Rollback` again to go forward (it named install.sh's
  option).
- With ImageMagick or vim installed, awterm's own `compare` and `view` no longer get a hint about what they print
  ("the loss became NaN" in `compare` is the report, not a new problem).
- `doctor` and `space` show the same free disk (what you can still write, in GB of 1024 MB).
- Everything awterm prints wraps between words at the window's width (the welcome, `setup`, `doctor`, `help`, `why`, the
  hints, `fit`, `check`, `train`'s plan and the rest), never inside a word. Commands to copy and the output of your
  programs and models are left whole.
- A line with `run` after other commands (`cd proj && run python3 train.py`) records one run, not two.

### New

- **One-command install** for Mac and Linux:
  `curl -fsSL https://github.com/aishwaryawambule/awterm-releases/releases/latest/download/install.sh | sh`.
  It checks every download against the release's `SHA256SUMS`, needs no sudo, keeps the version before an update
  (`--rollback`), and has `--uninstall`, `--dry-run` and `--add-to-path`. On Windows, `install.ps1` on its own downloads
  and checks the package the same way.
- Every release has a `SHA256SUMS` file to check downloads by hand.
- `get` downloads from any source: Hugging Face (private, gated, any format, datasets, a single GGUF file), ModelScope,
  Kaggle, NGC, GitHub releases, S3, GCS, Azure, Civitai and plain links. `--as` downloads into the current folder under a
  name you choose.
- `fit` says when files hold no weights.
- Small and quick: the command-line program is under 1.5 MB and starts in under 50 ms; the Mac download is under 3 MB.
- The Linux and Windows downloads unpack into one `awterm-<version>/` folder.

### First run and setup

- First run: a short welcome, once, in the terminal and in the app's first window: what works now, what is optional, and
  "type setup when you want it". Never in `awterm -c`, scripts or pipes; `AWTERM_NO_WELCOME=1` turns it off.
- `setup`: Ollama, a local model, notifications, the `awterm` command and API keys, one step at a time. Each step asks
  first and can be skipped; `setup <step>` runs one again. Nothing is installed for you.
- `setup model` lists the Ollama library's models that fit this computer, smallest first, with download size and a
  rough speed. No model is recommended: you pick one (or none), and `get` checks the fit before downloading it.
- `setup --check` shows where each step is and changes nothing; `doctor` shows the same lines.
- Without a local model, `why` on an unknown error, `?` and `chat` say so plainly ("a local model can help: type
  setup") and end with exit code 1, never with a connection error.
- Mac app: **awterm → Set Up…** runs `setup` in the window (only at its prompt), and the AI panel lists `setup`.
  **Install Command Line Tool…** and `setup cli` now make the same decisions (the engine's).
- In `setup`, Enter, n or s skips any step, and `r` checks Ollama again; no step asks forever.
- On WSL, `setup ollama` offers Ollama for Windows first, and says how this WSL reaches it (WSL 1 as it is; WSL 2
  through mirrored networking or `OLLAMA_HOST`).
- Already using awterm? You'll see the welcome once after updating; type `setup` any time.
