# YANG Paper Reader

YANG Paper Reader is a standalone Windows application for reading research PDFs, local parsing, notes, and assistance through your own Claude Code, Codex or Gemini (Antigravity CLI) account.

Watch the 2:30 introduction on YouTube: [YANG Paper Reader](https://www.youtube.com/watch?v=LzsCjgvVZKQ).

**Stable Windows release: 0.3.0.** Use the matching [official release](https://github.com/HHYang95/YANG_Paper_Reader_Public/releases/tag/0.3.0) and the installation instructions below. Confirm that the release contains its assets before you install. These instructions do not establish successful installation or hardware compatibility on your PC.

## Start here

Use this [official repository](https://github.com/HHYang95/YANG_Paper_Reader_Public) as the starting point. The main application logic is compiled and obfuscated, and its source remains private. Six small Python startup wrappers and one Windows command file are readable and remain under the application's terms. The Setup's script, the independent installation source, is publicly readable under AGPL-3.0-or-later.

Read the [installation guide](INSTALL_GUIDE.md) and the requirements below. You install the Reader with its Setup.

Download `YANG_Paper_Reader_Setup_0.3.0.exe` from the [0.3.0 release](https://github.com/HHYang95/YANG_Paper_Reader_Public/releases/tag/0.3.0). Its SHA-256 is e62f909af481720b3972244bbe2c3c177df803c1b189ce44c03cf56046710e5b; check it before you run the file, as the two PowerShell lines of the installation guide do. The Setup installs the program for your Windows account without administrator rights. It checks Python, the NVIDIA GPU and its driver, Claude Code, Codex or Gemini (Antigravity CLI) and the free disk space, with a link for a missing tool, and runs the parsing runtime setup at its end. Then start the Reader from the Start menu. The Setup and the program are not code-signed: Windows may ask you to choose More info, then Run anyway, and while Smart App Control is on they cannot run.

Install Python 3.12 (64-bit), the NVIDIA driver and your AI command-line tool separately, from their official instructions; the Setup does not install them, sign in or start the Reader. The installed program also holds the manual and the installation guide as pages that open in your web browser without an internet connection: User Manual and Install Guide in the Start menu open them, and User Manual in the Reader's Help & About opens the manual.

## Update an installed Reader

You can update from 0.2.0 or later, and you keep the large files. Do not uninstall first, and do not delete the parsing runtime folder.

1. Close the Reader.
2. Download `YANG_Paper_Reader_Setup_0.3.0.exe`, check its SHA-256 and run it over the installed version.
3. On **Parsing Runtime Folder**, keep the folder the Setup proposes.
4. On **Requirements**, clear the box **Set up the parsing runtime at the end of Setup** if the Reader parses papers now. Setup then keeps the existing 11 GB runtime folder and, when it can confirm Python, the GPU and that folder, refreshes only the program's link to it (`--profile-only`).

| Part | What the update does |
| --- | --- |
| The program | Writes the new files over the old ones and, as step 4 says, refreshes its link to the existing runtime |
| The parsing runtime folder (Python packages and OCR models, about 11 GB) | Keeps it; 0.3.0 uses the same packages and models as 0.2.0 to 0.2.7, so none is downloaded again |
| Your papers' notes, answers, settings and parsing data | Keeps them in `%APPDATA%\YANG Paper Reader`; previously parsed papers parse again locally with the 0.3.0 parser when opened |
| Python, the NVIDIA driver and your AI tool | Leaves them alone |

While **Review OCR Discrepancies Automatically with AI** is on in General Settings, the default, each previously parsed paper that parses again when you open it is then reviewed automatically: up to 32 discrepancy crops with their text go to your AI account. Turn the switch off before you reopen papers if you do not want this. If **Ready to Install** says that runtime setup does not run, run **Set Up Parsing Runtime** from the Start menu after Setup.

Section 6 of the [installation guide](INSTALL_GUIDE.md) has the details. To update with your own AI assistant, give it the update prompt in [AI_ASSISTED_SETUP.md](AI_ASSISTED_SETUP.md).

## Requirements and data use

Requirements:

- Windows 10 version 1809 or later, or Windows 11, 64-bit (x64)
- Python 3.12, 64-bit
- An NVIDIA GPU of compute capability 8.0 or higher, which supports bfloat16 (bf16), such as the GeForce RTX 30, 40 or 50 series, with NVIDIA driver 576.02 or newer
- Claude Code 2.1.330 or newer, Codex 0.171.0 or newer, or Antigravity CLI 1.5.28 or newer, signed in with your own account
- 4 GB of RAM, about 12 GB of free disk space for the program and the parsing runtime, and an internet connection during setup and for AI requests

Recommended: 12 GB of GPU memory or more, the figure that the maintainers of PaddleOCR-VL, the parsing tool, give in their pinned FAQ as the smallest configuration they have run.

Local parsing uses the first visible NVIDIA GPU (GPU 0), CUDA and bfloat16 (bf16); there is no CPU fallback. The minimums come from the published requirements of the tools the Reader uses, which the installation guide names, and the disk space is the size of a completed installation of the program and the parsing runtime.

Opening a paper sends bibliographic details to public lookup services. Review OCR Discrepancies Automatically with AI is on by default in General Settings: after fresh local OCR finishes on your PC, the Reader sends cropped PDF images with their local OCR text and any PDF text-layer excerpt for up to 32 detected discrepancies (at most 2 batches of 16) to your selected AI provider; turning that switch off ends automatic discrepancy checks, including one not yet finished. Automatic Paper Summary is off by default. If you enable it, opening a paper can send text and selected images to your AI provider for the summary and its updates. Setup does not open papers. After full Background Parsing, you can export the HTML Overview locally. Read the [manual](MANUAL.md) before you open your first paper.

If you use an AI assistant to install or update, give it [AI_ASSISTED_SETUP.md](AI_ASSISTED_SETUP.md). Keep account sign-in and credentials under your control.

## Limits and what to check

YANG Paper Reader parses your PDF on your PC with local OCR, and your own AI writes every answer and discrepancy suggestion; both can be wrong. Parsing can misread equations, tables and symbols, and it does not read text inside figures. The headings and captions it detects are not verified. Parsed Text and Equation Transcriptions mark what they could not confirm against the PDF's own text. AI discrepancy suggestions are stored apart from the original local OCR, marked AI Suggested · Check Original, and can be restored to the original local OCR with Use Original OCR. A page without embedded text cannot be searched or selected directly; use Parsed Text after full parsing. A scanned PDF with an OCR text layer can still expose incorrect characters. For each answer, the Reader checks that every quotation appears in the text the request sent. A request can use embedded PDF text, parsed text and source images; either text source can differ from the printed page. Sources marks a source whose quotation could not be matched to the text of its page as Check in the Paper, with its page: the Reader could not match the AI's quotation to that page, so open the page and check the passage. An answer with such a source is still shown, unless none of its sources could be matched; an image of the paper it cites, such as a Figure or Table, counts as matched. The Reader does not check the AI's own sentences, numbers, formulas, translations or extracted table values, or what it says about a figure or table. A PDF of more than 200 pages does not open, and the Paper Summary and Auto Highlight, which send the text of every page, are refused for a paper of more than 48 pages. Before you rely on an answer, open its sources and compare them with the page.

## Terms and support

- The application and its documentation use the [research and education terms](LICENSE): noncommercial research, teaching and learning are free; commercial use needs separate permission.
- The Setup's script, `install/YANG_Paper_Reader.iss`, the independent installation source, uses [AGPL-3.0-or-later](install/COPYING). Its [license scope](install/LICENSE-SCOPE.md) does not relicense the private application.
- Third-party components keep their original rights. The installed program includes `LICENSE.txt`, `NOTICE.txt`, `THIRD_PARTY_NOTICES.txt` and the referenced license/source information. Keep them with the program.

Share the official repository link. When reporting a problem there, include the version, failed stage and exact error, after removing paper content and personal details from logs. Installation checks do not certify every Windows/GPU combination or a successful AI request.

## Changes in 0.3.0

- Automatically review detected local OCR discrepancies after fresh local parsing using the AI model chosen in AI Settings (Review OCR Discrepancies Automatically with AI, on by default, up to 32 regions in 2 batches of 16).
- Store AI discrepancy suggestions apart from the PDF and original local OCR (`document.json` remains unchanged), mark reviewed passages as AI Suggested · Check Original with Original Local OCR and PDF Text Layer provenance, hold unreadable regions without fabricating prose, and restore original OCR per passage or for the whole paper at any time.
- Add manual Check with AI for any single passage in Parsed Text, plus Start AI Review, Retry AI Review, Stop AI Review and Review Remaining Discrepancies in Workspace, ordered cleanly before Automatic Summary Update. Turning the automatic switch off also ends an automatic review not yet finished, and a review interrupted by closing the Reader shows as Canceled in Workspace, with Retry AI Review, when the paper opens again.
- Improve local OCR layout, section, Contents and YANG section-action marker detection: filter garbled non-heading layout boxes, promote front-matter Abstract headings, merge wrapped multi-line section headings into one Contents entry and one section button, preserve numeric tokens and signs, recover continued appendix tables, and hold dense OCR repetition loops cleanly.
- Move Open PDF, Recent PDFs and the Settings menu to the top header, move Focus Mode (Ctrl+Shift+F) to the reading toolbar, rename the right panel to Answers & Notes, and make 5-Sentences Summary a compact button on the left.
- Support Text Size from 80% to 120%, Default Window Sizes with Restore Size in General Settings, remembered Reader and answer-window size and position, Enlarge Source and Back to Answer on saved images, and a 50-visit history of answers and notes within the open PDF.
- Dim the PDF page subtly only while reading interaction is blocked, name local OCR explicitly in parsing status and guidance, and show Start Background Parsing directly in Workspace after clearing the current PDF's parsing data.
- Refresh the parsing runtime link automatically with `--profile-only` when updating from an earlier version (0.2.0 to 0.2.7) with runtime setup cleared, where Setup can confirm Python, the GPU and the existing runtime folder, keeping that 11 GB folder without downloading packages or models again; Ready to Install says whether the refresh runs.
