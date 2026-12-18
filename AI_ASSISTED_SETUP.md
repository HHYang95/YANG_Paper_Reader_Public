# Install or update with help from your Claude or Codex

**Stable Windows release: 0.3.0.** Start from the [official repository](https://github.com/HHYang95/YANG_Paper_Reader_Public) and its matching release. Verify actual download availability and each result; do not infer them from the existence of these instructions.

Read [INSTALL_GUIDE.md](INSTALL_GUIDE.md) first. You install and update the Reader with its Setup, `YANG_Paper_Reader_Setup_0.3.0.exe`, which holds the compiled and obfuscated program. Your AI can check the requirements, download the Setup, check its SHA-256 with the guide's two lines and read the logs after a failure. You go through the Setup's pages, sign in and start the Reader yourself.

- The main source remains private. Small readable startup files in the application keep the application's terms; the Setup's script alone uses AGPL-3.0-or-later.
- Python, the NVIDIA driver and your AI command-line tool are separate installations from their vendors. Account sign-in remains yours.

## Update: what may change and what must stay

| Part | Where it is | In an update |
| --- | --- | --- |
| The program | `%LOCALAPPDATA%\Programs\YANG_Paper_Reader`, or the folder shown as `InstallLocation` | The Setup writes the new files over the old ones and, when it can confirm Python, the GPU and the existing runtime, refreshes its link to that runtime (`--profile-only`). Nobody deletes it by hand. |
| The parsing runtime: Python packages and OCR models, about 11 GB | The folder shown as `RuntimeFolder` | Stays. Never delete, move, rename or download it again. |
| Notes, answers, settings and parsing data | `%APPDATA%\YANG Paper Reader` | Stays. Never open, change or delete it. Previously parsed papers refresh locally with the 0.3.0 parser when opened; while Review OCR Discrepancies Automatically with AI is on, each new parse sends up to 32 discrepancy crops with their text to your AI account. |
| Python, the NVIDIA driver, the AI tool | Their own places | Stay as they are. |

You can update from 0.2.0 or later. 0.3.0 uses the same parsing packages and models as 0.2.0 to 0.2.7.

### Copyable prompt to update

```text
Help me update YANG Paper Reader to 0.3.0 from https://github.com/HHYang95/YANG_Paper_Reader_Public using README.md, INSTALL_GUIDE.md (section 6) and AI_ASSISTED_SETUP.md.

Replace only the Reader's own program. Keep the parsing runtime folder (Python packages and OCR models, about 11 GB) and my data in %APPDATA%\YANG Paper Reader. Do not delete, move, rename or download them again, and do not uninstall the Reader first.

1. Read what is installed and tell me the version, the program folder and the runtime folder. This line only reads:
   Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\YANG.PaperReader_is1' | Select-Object DisplayVersion, InstallLocation, 'Inno Setup CodeFile: RuntimeFolder'
   If it shows nothing, stop and ask me how I installed the Reader.
2. Check that the runtime folder exists and holds yang-paper-reader-runtime.txt, python-cu129 and models. Do not change anything in it.
3. Check on the release page that 0.3.0 is published with YANG_Paper_Reader_Setup_0.3.0.exe.
4. Ask me to close the Reader. Do not end its process yourself.
5. Download the Setup and check its SHA-256 with the two PowerShell lines in section 3 of INSTALL_GUIDE.md, which start the Setup only when the SHA-256 matches. Run no installer silently and no remote script.
6. I go through the Setup's pages myself. Remind me to keep the proposed runtime folder on the page Parsing Runtime Folder: it must be the folder from step 1, whatever the row on disk space says. Ask me whether the Reader parses papers now. If it does, remind me to clear the box Set up the parsing runtime at the end of Setup on the page Requirements, so Setup keeps the 11 GB runtime folder and refreshes only the runtime link (--profile-only). On the page Ready to Install, Runtime setup should then read Refreshes the runtime link only; if it reads Does not run, remind me to run Set Up Parsing Runtime from the Start menu after Setup. Note that previously parsed papers will parse again locally with the 0.3.0 parser when opened while my notes and answers stay intact, and that while Review OCR Discrepancies Automatically with AI is on in General Settings, the default, each new parse sends up to 32 discrepancy crops with their text to my AI account.
7. When the Setup has finished, run the line of step 1 again and tell me whether it shows 0.3.0 and the same runtime folder. If the runtime setup or link refresh ran and the Setup's last page says that the parsing runtime is not ready, read with me the lines it shows and the logs folder in the runtime folder. Do not delete runtime data to fix it.
8. I start the Reader from the Start menu myself. Do not open a paper or start an AI request as a check.

Explain each command before you run it. Finish with what changed, what stayed, the checks you ran and their results.
```

## Install: checklist

1. Check first whether YANG Paper Reader is already installed by reading `HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\YANG.PaperReader_is1` (`DisplayVersion`, `InstallLocation`, `'Inno Setup CodeFile: RuntimeFolder'`). If an earlier version is present, switch to the update steps above so the existing runtime folder is kept.
2. Confirm that the official release 0.3.0 is published and that its page holds `YANG_Paper_Reader_Setup_0.3.0.exe`.
3. Check Windows 64-bit, Python 3.12 x64, the NVIDIA GPU and its driver, Claude Code, Codex or Gemini (Antigravity CLI) and disk space against the guide's requirements. Use the guide's official links. Do not silently replace Python, install a compiler or disable a security policy.
4. Download the Setup with the first of the guide's two PowerShell lines and check its SHA-256 with the second, which starts the Setup only when the SHA-256 matches. Run no installer silently and no remote script.
5. Go through the Setup's pages yourself: the program folder, the runtime folder, and the Requirements page with its box Set up the parsing runtime at the end of Setup. With that box checked, the runtime setup runs at the end of the Setup and ends with a GPU check.
6. If the runtime setup fails, the program stays installed. Read the lines the Setup's last page shows, the `logs` folder in the runtime folder and the log of the Setup that the page names, and fix the cause; then run Set Up Parsing Runtime from the Start menu, or run the Setup again. Do not delete runtime data.
7. Sign in yourself through the AI vendor. The assistant may check versions, but must not collect credentials, tokens, authentication files or browser-session data.
8. Start the Reader from the Start menu yourself. Check Ready to Read and AI Settings without opening a paper, then stop. Open a paper or make an AI request only later, as a separate choice.
9. Record versions, paths, results, logs and unknowns. A plan, an old measurement or a passed setup check does not prove that parsing works on this PC or that an AI request succeeds.

### Copyable prompt to install

```text
Help me install YANG Paper Reader from https://github.com/HHYang95/YANG_Paper_Reader_Public using README.md, INSTALL_GUIDE.md and AI_ASSISTED_SETUP.md.

Before downloading anything, check whether a version is installed already with this read-only line:
  Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\YANG.PaperReader_is1' -ErrorAction SilentlyContinue | Select-Object DisplayVersion, InstallLocation, 'Inno Setup CodeFile: RuntimeFolder'
If any version is installed already, stop and use the update prompt of AI_ASSISTED_SETUP.md instead so my existing runtime folder is preserved.

Next check the public release status. The target is 0.3.0; do not claim it is available merely because the files describe it. The Reader installs with its Setup, YANG_Paper_Reader_Setup_0.3.0.exe, from the release page. Do not build the private application source or invent download URLs.

Explain each command before you run it. Keep the protected application and its minimal readable startup files under their application terms, separate from the Setup's script under AGPL-3.0-or-later. Preserve third-party rights and supplied notices.

Check my PC against the requirements in INSTALL_GUIDE.md: Windows, Python 3.12 x64, the NVIDIA GPU and its driver, Claude Code, Codex or Gemini (Antigravity CLI), and disk space. Record the exact Python version. Use official current vendor instructions for missing external tools, without automatically replacing an existing Python, installing unrelated build tools or signing into my AI account.

Explain that local parsing uses GPU 0 and bf16 with no CPU fallback, and that the GPU memory the guide recommends is a recommendation, not a guarantee.

Download the Setup and check its SHA-256 with the guide's two PowerShell lines, which start the Setup only when the SHA-256 matches. Run no installer silently and no remote script. I go through the Setup's pages myself.

If the runtime setup fails, read with me the lines the Setup's last page shows, the logs folder in the runtime folder and the log of the Setup that the page names. Help me fix the cause; then I run Set Up Parsing Runtime from the Start menu, or the Setup again. Do not delete runtime data, alter verification, skip the GPU check, add CPU fallback or change precision to suppress a failure.

Leave sign-in and starting the Reader to me. Do not open a paper or start a Reader AI request as an installation check. Explain Review OCR Discrepancies Automatically with AI (on by default), optional Paper Summary requests (off by default) and public metadata lookup before I open my first paper.

Finish with exactly what changed, checks actually run, results, log paths and remaining limits. Do not claim that the GPU, AI requests or other PCs work from old results or setup checks.
```

## The audit step

The audit step of the runtime setup compares the installed packages with the package list shipped with the Reader, on this PC. After an audit failure, read `artifact-audit.pending.json` and `logs\audit.log` in the runtime folder. Do not disable antivirus or bypass hash checks.
