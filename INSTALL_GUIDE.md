# Install or update YANG Paper Reader on Windows

**Stable Windows release: 0.3.0.** These instructions apply to the matching [official release](https://github.com/HHYang95/YANG_Paper_Reader_Public/releases/tag/0.3.0) and its Setup, `YANG_Paper_Reader_Setup_0.3.0.exe`. If a version is installed already, go to section 6.

## 1. Requirements

| Item | Minimum |
| --- | --- |
| Windows | Windows 10 version 1809 or later, or Windows 11; 64-bit, on an Intel or AMD (x64) processor |
| Python | Python 3.12, 64-bit, from python.org |
| GPU | An NVIDIA GPU of compute capability 8.0 or higher, which supports bfloat16 (bf16), such as the GeForce RTX 30, 40 or 50 series |
| GPU driver | NVIDIA driver 576.02 or newer, the driver NVIDIA lists for CUDA 12.9 |
| AI tool | Claude Code 2.1.330 or newer, Codex 0.171.0 or newer, or Antigravity CLI 1.5.28 or newer, signed in with your own account |
| Memory | 4 GB of RAM |
| Disk | About 12 GB of free disk space for the program and the parsing runtime |
| Network | An internet connection during setup and for AI requests |

- Parsing runs only on the first NVIDIA GPU (GPU 0); there is no CPU fallback.
- You need no CUDA Toolkit: the runtime setup installs its own CUDA and cuDNN packages.
- On the GeForce RTX 50 series, this release's parsing packages have not been confirmed.
- The disk figure is the size of a completed installation; downloads and extraction need temporary space beyond it.
- The other figures are minimums from the published requirements of Python, CUDA, cuDNN, PaddlePaddle, PaddleOCR-VL, Electron, Claude Code, Codex and Antigravity CLI.
- Recommended: 12 GB of GPU memory or more, the smallest that PaddleOCR-VL's maintainers report running in their [pinned FAQ](https://github.com/PaddlePaddle/PaddleOCR/issues/16823), and the newest driver.

## 2. Get what is missing

The Setup does not install Python, the NVIDIA driver or your AI tool; get what is missing from the official sources below.

### Python

The runtime setup accepts any 64-bit Python 3.12 release.

1. Get the Windows installer (64-bit) from Python's [official release page](https://www.python.org/downloads/release/python-31210/).
2. Install it without replacing or downgrading an existing Python automatically.
3. Open a new PowerShell window and run:

```powershell
py -3.12 --version
py -3.12 -c "import struct; print(struct.calcsize('P') * 8)"
```

4. Check for Python 3.12.x and `64`.

- **Limit:** another major or minor Python version, or a 32-bit installation, cannot run the parsing.

### GPU and disk space

Check the GPU and the free disk space.

1. Install the GPU's driver from [NVIDIA](https://www.nvidia.com/en-us/drivers/) if needed.
2. If your runtime folder will be on another drive, replace `C` in the second line below.
3. Run these two lines in PowerShell:

```powershell
nvidia-smi
(Get-PSDrive C).Free / 1GB
```

### Your AI tool and account

Install Claude Code, Codex or Gemini (Antigravity CLI), and sign in.

1. Follow the vendor's current procedure: [Claude Code's native Windows setup](https://code.claude.com/docs/en/setup#install-on-native-windows) or [OpenAI's Codex CLI instructions](https://developers.openai.com/codex/cli/).
2. For Gemini, install [Antigravity CLI](https://antigravity.google/docs/getting-started/?tab=cli), run `agy --version` and `agy models`, and sign in. For the other runtimes, check with `claude --version` or `codex --version`.
3. Sign in yourself through the vendor's flow.

- A browser login or desktop application alone does not establish that the Reader finds the command-line tool. A version check alone does not verify sign-in. Open AI Settings to check the account and model list.
- With several browser accounts, check that the vendor's sign-in page uses the account you intend to use in the selected command-line tool. If a Reader request reports a sign-in error, sign in to that tool again and retry.
- **Limit:** with Claude Code older than 2.1.330, Codex older than 0.171.0 or Antigravity CLI older than 1.5.28, AI Settings asks for an update; no AI request goes through it.

## 3. Install with the Setup

The Setup installs the program for your Windows account and asks for no administrator rights. Take it and this guide only from the official repository and its release page. Before downloading or running Setup, check whether an earlier version is already installed (section 6, "See what is installed") so you keep your existing runtime folder if one is present.

1. The Setup's SHA-256 is e62f909af481720b3972244bbe2c3c177df803c1b189ce44c03cf56046710e5b. In PowerShell, run the two lines below; they download the Setup and start it only when its SHA-256 matches.

```powershell
Invoke-WebRequest -UseBasicParsing -Uri https://github.com/HHYang95/YANG_Paper_Reader_Public/releases/download/0.3.0/YANG_Paper_Reader_Setup_0.3.0.exe -OutFile .\YANG_Paper_Reader_Setup_0.3.0.exe
if ((Get-FileHash .\YANG_Paper_Reader_Setup_0.3.0.exe -Algorithm SHA256).Hash -eq 'e62f909af481720b3972244bbe2c3c177df803c1b189ce44c03cf56046710e5b') { Start-Process .\YANG_Paper_Reader_Setup_0.3.0.exe } else { Write-Error 'The SHA-256 does not match. Do not run this file.' }
```

2. If Windows shows "Windows protected your PC" for a Setup whose SHA-256 matched, choose **More info**, then **Run anyway**.
3. On **License Agreement**, read the license.
4. Go on from **Select Destination Location**, which shows the program folder; an update skips this page.
5. On **Parsing Runtime Folder**, choose a new or empty folder, or an earlier installation's runtime folder, whose runtime is not downloaded again.
6. On **Requirements**, read its checks; none stops the installation, and a missing tool shows its official link.
7. Keep or change the box **Set up the parsing runtime at the end of Setup**. It starts checked only when both the Python and GPU checks pass. If it starts unchecked, read the results above it; you can check it yourself to run runtime setup. This choice does not change the supported requirements.
8. On **Ready to Install**, check the runtime folder and whether the runtime setup runs.
9. With the box checked, wait while the runtime setup downloads packages and models; this can take a long time.
10. On the last page, read whether the parsing runtime is ready.
11. Start the Reader as section 4 says.

- The first time, **Parsing Runtime Folder** proposes `C:\YANG_Paper_Reader_Runtime`.
- With the box unchecked, **Set Up Parsing Runtime** in the Start menu sets the runtime up later.
- **Limit:** the runtime folder lies on a local fixed drive, apart from the program folder, with at most 60 characters and no spaces.
- **Limit:** it may not be a linked, synchronized or network folder, or hold files the runtime setup did not make.
- **Limit:** the Setup and the program are not code-signed; while Smart App Control is on, Windows blocks them and allows no exception.
- **If it stops:** when the parsing runtime is not ready, follow section 5.

A matching SHA-256 shows that the file is the one this guide names, not that its source can be trusted. The Setup is built with Inno Setup, whose site is [jrsoftware.org](https://jrsoftware.org/).

The Setup's script, `install/YANG_Paper_Reader.iss`, is readable under AGPL-3.0-or-later, with its [AGPL text](install/COPYING) and [license scope](install/LICENSE-SCOPE.md); the application has its own [LICENSE](LICENSE).

## 4. Start the Reader for the first time

Check the Reader once before the first paper.

1. Start **YANG Paper Reader** from the Start menu.
2. Read the installed `LICENSE.txt`, `NOTICE.txt` and `THIRD_PARTY_NOTICES.txt` in the program folder.
3. Do not open a paper at this first start.
4. Check **Ready to Read** and **AI Settings**.
5. If AI Settings shows your AI tool as **Unavailable**, open **Where the Reader Looked** there and follow the vendor's guidance.

- From the Start menu, **User Manual** and **Install Guide** open the installed manual and this guide in your web browser, offline.
- In the Reader's Help & About, **User Manual** opens the manual too.
- **If it stops:** if Windows warns about or blocks the Reader, keep the exact message and respect organizational protections.

### Before you open a paper

Decide what opening a paper may send.

1. Choose a paper you may transmit, and accept the account usage before you open it.
2. Automatic AI discrepancy review (`Review OCR Discrepancies Automatically with AI`) is on by default in **General Settings**. Turn it off before opening a paper if you want local OCR only without automatic AI discrepancy checks.
3. Automatic summaries are off by default. To keep them off, leave **Start Paper Summary Automatically** off in **General Settings**.
4. Read section 1 of the [manual](MANUAL.md).

- **Sent:** while **Review OCR Discrepancies Automatically with AI** is on, fresh local OCR sends cropped original PDF images with their local OCR text and any PDF text-layer excerpt for up to 32 detected discrepancies (at most 2 batches of 16) to your selected AI account.
- **Sent:** opening a new PDF, only if you enable **Start Paper Summary Automatically**, can send every page's text for a Paper Summary.
- **Sent:** then parsed text and selected source images for a Summary Update, both through your own AI account.
- **Sent:** bibliographic details go to public lookup services.

## 5. If the runtime setup fails

The runtime setup installs 111 pinned Python packages, downloads and verifies two models, and checks the GPU.

1. Keep the failed step, the error and the logs, and fix the cause as the table below says.
2. Run **Set Up Parsing Runtime** from the Start menu, or run the Setup again, which also lets you choose another runtime folder.

| What failed | What to do |
| --- | --- |
| Python 3.12 was not found | Install Python 3.12, 64-bit (section 2). |
| The runtime folder holds files that the runtime setup did not make | Run the Setup again with a new or empty runtime folder; do not clear an unrelated folder. |
| Package or model failure | Read `logs\packages.log` or `logs\models.log`; keep package pins and model revisions. |
| GPU, import/DLL, numerical or timeout failure | Read `logs\preflight.log` and any `preflight.pending.json`, which does not mean the check passed. |
| Audit failure | Read The audit step below. |

- The logs are in the runtime folder.
- The runtime setup ends with `Runtime ready.` when its checks passed; that verifies no paper or AI request.
- A retry reuses verified downloads and downloads incomplete or damaged packages again.
- **Limit:** the GPU check stops the runtime setup when the GPU cannot run the parser; an earlier pass does not count.
- **Limit:** the GPU check stops after 180 seconds.

### The audit step

The audit step checks the installed packages against the pinned lock and the package list shipped with the Reader.

1. When the audit fails, keep `artifact-audit.pending.json` and `logs\audit.log` from the runtime folder.
2. Report the exact error.

- **Sent:** the audit makes no external request; the package and model downloads are separate network stages.

## 6. Update with a new Setup

A new version's Setup installs over the earlier one, from 0.2.0 on. You do not uninstall first, and the large files stay.

1. Close the Reader.
2. Open the [latest release](https://github.com/HHYang95/YANG_Paper_Reader_Public/releases/latest). Download and start its Setup with the two PowerShell lines in section 3 of that release's own guide.
3. On **Parsing Runtime Folder**, keep the folder the Setup proposes: the one you chose before.
4. On **Requirements**, clear the box **Set up the parsing runtime at the end of Setup** if the Reader parses papers now. Setup then keeps the existing 11 GB runtime folder and, when it can confirm Python, the GPU and that folder, runs a quick link refresh (`--profile-only`) so the 0.3.0 program connects to it without downloading packages or models again.
5. On **Ready to Install**, check the runtime folder. With the box cleared, **Runtime setup** reads "Refreshes the runtime link only". If it reads "Does not run", Setup could not confirm Python, the GPU or the kept runtime folder: install anyway, then run **Set Up Parsing Runtime** from the Start menu before you parse. Click **Install**.
6. Start the Reader from the Start menu. **About**, in Help & About, names the version.

| Part | Where it is | What the update does |
| --- | --- | --- |
| The program | `%LOCALAPPDATA%\Programs\YANG_Paper_Reader`, unless you chose another folder | Writes the new files over the old ones and refreshes the program's link to the runtime (`--profile-only`) when step 5 reads "Refreshes the runtime link only" |
| The parsing runtime: Python packages and OCR models, about 11 GB | The runtime folder you chose | Keeps it |
| Notes, answers, settings and parsing data | `%APPDATA%\YANG Paper Reader` | Keeps them; previously parsed papers parse again locally with the 0.3.0 parser when opened, and are then reviewed by AI as described below |
| Python, the NVIDIA driver and your AI tool | Their own places | Leaves them alone |

- 0.3.0 uses the same parsing packages and models as 0.2.0 to 0.2.7, so an update from one of these does not download the runtime again. Because 0.3.0 updates the local parser normalizer, Setup refreshes the runtime profile link, as step 5 shows, and the Reader parses previously parsed papers locally when you next open them, while your notes, highlights and answers stay intact.
- **Sent:** while **Review OCR Discrepancies Automatically with AI** is on in General Settings, the default, each of these new parses is followed by the automatic AI discrepancy review, which sends up to 32 discrepancy crops with their text to your AI account. Turn the switch off before you reopen papers if you do not want this.
- Check the box **Set up the parsing runtime at the end of Setup** if parsing fails now. The runtime setup then checks the packages, the models and the GPU again and downloads only what is missing or damaged. After it, the Reader parses each paper again when you open it, and that new parse is reviewed by AI as the bullet above says.
- The row on disk space counts a full new installation. In an update, keep the proposed runtime folder whatever that row says.
- **Limit:** do not delete, move or rename the runtime folder. Without it, the packages and models are downloaded again.

### See what is installed

These lines show the installed version, the program folder and the runtime folder; they change nothing.

```powershell
Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\YANG.PaperReader_is1' | Select-Object DisplayVersion, InstallLocation, 'Inno Setup CodeFile: RuntimeFolder'
```

### Remove the program first

You need this only to repair a damaged program folder.

1. Write down the runtime folder that the line above shows.
2. Uninstall **YANG Paper Reader** from the list of installed apps in Windows Settings. Your data and the runtime folder stay.
3. Run the new Setup and enter that runtime folder on **Parsing Runtime Folder**. Check the box **Set up the parsing runtime at the end of Setup**: the runtime setup then connects the folder to the program again. After it, the Reader parses each paper again when you open it, and while **Review OCR Discrepancies Automatically with AI** is on, each new parse is reviewed by AI as the Sent bullet of this section says.

## 7. Uninstall

Uninstalling removes the program, not your data.

1. Uninstall **YANG Paper Reader** from the list of installed apps in Windows Settings.
2. To remove your data and the runtime too, keep copies of the records you want, then delete both folders yourself.

- It removes the program folder, its Start-menu entries and its entry in that list.
- It leaves `%APPDATA%\YANG Paper Reader`, which holds your data, and the runtime folder.
- It leaves Python, the NVIDIA driver, your AI tool and the HTML Overviews you saved.
- It leaves in `%TEMP%` each Setup run's log and a folder of about 7 MB ending in `-uninstall.tmp`, which you can delete.

## 8. Report a problem

1. Review the logs for paper content and personal paths before you share them.
2. Report through the official repository what was installed, the exact versions, the failed step and the log locations.

- These instructions do not establish that the Reader installs and runs on every PC or that an AI request succeeds.
