# YANG Paper Reader: Standalone Manual

**Stable Windows release: 0.3.0.** This manual describes the standalone program.

- Start with [README.md](README.md) and [INSTALL_GUIDE.md](INSTALL_GUIDE.md) in the official public repository. To update from an earlier version (0.2.0 to 0.2.7), read section 6 of the installation guide.
- Every AI request runs on your own account, through the Claude Code, Codex or Gemini (Antigravity CLI) program you signed in to, and counts on that account.
- This manual is also installed as MANUAL.html, with pictures; User Manual, in the Start menu and Help & About, opens it in your web browser.
- Read LICENSE.txt, NOTICE.txt and THIRD_PARTY_NOTICES.txt in the program folder; the Setup's script has its own AGPL-3.0-or-later [license](install/COPYING) and [scope](install/LICENSE-SCOPE.md).

## 1. Open a paper

### Open PDF

Opens and parses a paper.

1. Click Open PDF, press Ctrl+O, or drop a PDF on the window.
2. Choose a PDF from a local folder.

- Preparing Page Layout shows until every page is ready; then you can read.
- The footer reads Background Parsing, then Tools Ready; Background Parsing runs local OCR on your PC.
- If parsing did not start, or you cleared this PDF's parsing data, choose Start Background Parsing in Workspace or General Settings.
- **Sent:** the DOI, or else the title, first author and year, to Crossref (api.crossref.org); once matched, the journal's name to lab.peptide.ink.
- **Sent:** after the full parsing, while Review OCR Discrepancies Automatically with AI is on in General Settings (the default), up to 32 detected discrepancy crops with their OCR text and any PDF text-layer excerpt go to the runtime chosen in AI Settings; see General Settings in section 10.
- **Limit:** a PDF of more than 200 pages, or in a linked or network folder, is not opened.
- **If it stops:** at Layout Preparation Needs Attention, click Retry Layout, or Continue Without Parsing to read the PDF's own text.

### Paper Summary

Summarizes the whole paper.

1. Click Make Paper Summary in the Summary tab of Answers & Notes or in the 5-Sentences Summary window.
2. To have it start by itself for each new PDF, turn on Start Paper Summary Automatically in General Settings. It is off by default.

- The Paper Summary appears as a card under Summary.
- With the switch on, one Summary Update after the full parsing checks the Paper Summary and fills what it lacks.
- **Sent:** every page's text without page images: the parsed text after the full parsing, else the PDF's own text.
- **Sent:** at the Summary Update, the Paper Summary, the parsed text and the images of Figures its notes name, and of such Tables or Equations whose parsed text is unclear.
- **Limit:** the Paper Summary, the Summary Update and Auto Highlight refuse a paper of more than 48 pages before sending anything.

## 2. Reopen a paper or open another

### Recent PDFs

Reopens a paper where you stopped, with its notes and answers.

1. Click Recent PDFs.
2. Choose a paper, or find one in the search field by title, author, year, journal, DOI or file name.

- It lists up to 10 papers, newest first; the search also finds older ones.
- **Sent:** the lookup of section 1 again; a Paper Summary once tried does not start again by itself.
- **Sent:** after an update from an earlier version (0.2.0 to 0.2.7), or once a paper's parsing data expired seven days after it was last opened, the paper is parsed again when you open it, and that new parse is reviewed by AI as in section 1 while the switch is on.
- **If it stops:** for PDF Unavailable, use Open PDF; if the file moved or was replaced, choose Open Preserved Copy.
- **If it stops:** where the list cannot be read, Reset Paper List starts a new one and keeps the unreadable file.

### Papers

Sorts the papers you opened.

1. In Recent PDFs, click Papers.
2. Choose a paper to see its details, then Open PDF to switch to it.

- Favorite, Status & Memo keeps your own marks on this PC; Reading Details shows your progress.

### Open Another PDF

Opens another PDF while one is open.

1. Drop one PDF file on the window, or use Open PDF or Recent PDFs.
2. If the Reader is still working, choose Stop Work and Open to stop its running work and open the chosen PDF, or Go Back to keep the current PDF and its work running.

- If parsing remains stopped when you return to a paper, open Workspace and choose Retry Parsing.
- **Limit:** dragging anything but one PDF file shows Cannot Open This File.

## 3. Read and move around

Nothing here is sent, except Check with AI and Review Remaining Discrepancies in Parsed Text; a web link you click in the PDF opens in your web browser.

### Reading toolbar

Turns pages and zooms.

1. Use the Previous page and Next page arrows or the page number box, or scroll.
2. Choose a zoom from 50% to 200%, or click Fit Width.

- Fit Width stays blue while the page follows the width of the window. Ctrl+Plus and Ctrl+Minus zoom one step; Ctrl+0 sets Fit Width.
- The Reader keeps your page, scroll place and zoom for the next time.

### Panels and Focus Mode

Give the page more room.

1. Drag a panel's edge, or use the button on it to fold the panel away.
2. Click Focus Mode or press Ctrl+Shift+F to hide both panels. Choose Restore Panels or use the shortcut again to bring them back.

- Ask Whole Paper and Capture Area move above the PDF. When an answer is available, the strip below the page gives you a preview and Open Window. You can leave the answer window open while switching modes.

- In a narrow window, Document, Paper and Answers & Notes at the top switch between the three parts.

### Contents

Jumps to a part of the paper.

1. Click an entry under Contents in the left panel, or a link in the PDF.
2. Click Back (Alt+Left), beside the page number, to return.

- Contents lists the title and sections local parsing detected, with their pages, aligned with the section buttons on the pages (or the PDF's readable outline while layout is still preparing).
- The list above it switches to PDF Outline (when the PDF has a readable outline of its own), Bookmarks, Figures, Tables or Equations.

### Bookmarks

Keeps pages to come back to.

1. Click Bookmark in the left panel to mark the page you are on; click Saved to remove the mark.
2. Choose Bookmarks above the Contents list to see them.

- **If it stops:** where the bookmarks cannot be read, Reset Bookmarks starts a new list and keeps the unreadable file.

### Find in PDF

Finds words on the pages.

1. Press Ctrl+F and type at least 2 characters.
2. Press Enter or Shift+Enter to step through the matches; Escape closes the bar.

- **Limit:** a page with no embedded text, such as a scanned page, cannot be searched or selected: use Parsed Text.

### Parsed Text

Shows the text the parsing read.

1. After the full parsing, click Parsed Text in the reading toolbar and choose a page.
2. Click Copy Reading to copy a passage's text, its mathematics as LaTeX.
3. To go through the uncertain passages alone, turn on Only Passages to Check and click Next Passage to Check.

- An uncertain passage offers View Original at its PDF location. Uncertain means the text could not be compared or differs; it does not establish an error.
- Where the Reader can isolate a word difference, Compare the Differing Word shows the parsed phrase and the phrase of the PDF text layer. Copy Reading stays as it is.
- When Review OCR Discrepancies Automatically with AI is on in General Settings, your selected AI model checks detected OCR discrepancies after fresh local parsing. Suggestions are marked AI Suggested · Check Original, keep Original Local OCR and PDF Text Layer provenance, and can be restored per passage with Use Original OCR or per paper with Use Original OCR for All. Unreadable regions stay held as Unreadable in Original · Source Hold.
- Click Check with AI on any passage to review that single region on demand with your selected AI model; click Cancel while it runs to stop it.
- The PDF text layer can itself contain OCR errors. Use View Original to check the printed word.
- **Sent:** Check with AI sends one passage's crop with its OCR text and any PDF text-layer excerpt; Review Remaining Discrepancies sends up to 2 batches of 16 crops with their text per click, also while the automatic switch is off.

## 4. Paper Information and the 5-Sentences Summary

### Paper Information

Shows the paper's details, citations and metrics.

1. Click Paper Information in the left panel.
2. Click Copy Title, or Copy Citation after choosing BibTeX, APA, Vancouver or Harvard.

- It lists the title, authors, journal, year and DOI, then Citations, Impact Factor and Quartile with their source.
- **Sent:** opening Paper Information can start the lookup of section 1 when none has finished for the paper's current details.
- **Sent:** Refresh repeats the lookup of section 1; a link here opens in your web browser.
- **If it stops:** for Unmatched, check the PDF's DOI; for Unavailable, the connection; click Retry or Refresh. Still Unavailable: the source has none.

### 5-Sentences Summary

Shows the Paper Summary in five sentences.

1. Click 5-Sentences Summary below Paper Information to open it.
2. Where no Paper Summary is completed, queued or running, click Make Paper Summary.

- A window shows the five sentences as your AI wrote them.
- After a confirmed sign-in or runtime failure, Retry Paper Summary stands instead of Make Paper Summary.
- **Sent:** Retry Paper Summary sends one new request for this PDF, with the text Make Paper Summary sends.
- **Limit:** Retry Paper Summary is available once per PDF (NOTICE.txt, item 4).
- **If it stops:** at Paper Summary Needs Attention, click it, read why, and use the button it offers.

## 5. Select text: Translate, Ask, Copy, Highlight, Note

Select text in the PDF: a small bar above it holds Translate, Ask, Copy, Highlight and Note. Copy, Highlight and Note send nothing.

A request may add one more request with more source from the same PDF, which can include whole pages as images. If one stops, see Retry (section 7).

### Translate

Translates the selection.

1. Click Translate.

- A card appears under Translate, in the Answer Language of AI Settings.
- **Sent:** the selected text with original images cut from the page. A selection that runs from one column to the next can be sent as separate images. An image can include short neighboring text on the same line.

### Ask

Asks your AI about the selection.

1. Click Ask.
2. Type your question, or press Tab for the suggested one, and press Enter.

- The answer comes as a card under Explanation; a notice offers Open.
- The first question on a selection shows a reminder that Ask may include nearby text or images from the PDF.
- **Sent:** your question and selection, with the context that belongs to it: after the full parsing, parsed passages and related Figures, Tables or Equations; before it, nearby text and images.
- **Limit:** text with a faulty embedded character can differ from the printed page. Compare it with the page before you rely on an answer.

### Copy

Copies the selection as one paragraph.

1. Click Copy.

### Highlight

Marks the selection in color.

1. Click Highlight.

- The mark takes the Default Highlight Color of General Settings, yellow at first; its card goes under Notes.
- A click on the mark opens its Request Details, where another of the five colors repaints it.

### Note

Saves your own note on the selection.

1. Click Note.
2. Type the note in Source Note and press Enter.

- The note appears under Notes. Choose Edit Note in Request Details to change it, or to add one to a highlight.

## 6. Sections, Figures, Tables, Equations and Capture Area

Except for Summary and LaTeX, a request may add one more request with more source from the same PDF; for a Figure, Table or Equation it can include whole pages as images.

### Section Summary

Summarizes one section, or answers about it.

1. Click the small logo button beside a section heading.
2. Click Summary or Ask.

- Summary adds a card under Summary; Ask, offered once full parsing finishes or stops, opens Ask About This Source and answers under Explanation.
- **Sent:** Summary sends the section's text and named Figures' and Tables' text and captions.
- **Sent:** after the full parsing, Ask sends its parsed text, Figures it holds or names, and images of such Tables or Equations with unclear parsed text; if full parsing stopped or could not run, the section's text and captions the Reader can identify instead (or the section's original page images on scanned pages with no embedded text).
- **If it stops:** at Section Is Still Being Prepared, wait until every page's layout is ready.

### Ask on a Figure, Table or Equation

Asks your AI about one Figure, Table or Equation.

1. Point inside it: its bar shows Ask, Copy Image and Save Image, with LaTeX for an Equation and Export Data for a Table.
2. Click Ask.
3. Type your question and press Enter.

- The answer comes under Explanation; a small answer box in its corner or beside it opens its answers.
- Copy Image and Save Image copy or save its picture as cut from the page, and send nothing.
- **Sent:** its image and caption, the paragraphs that refer to it and those around it, as text and images.
- **Limit:** the AI is asked to keep a Table's names, units and symbols as printed and to leave unclear cells open. Nothing verifies its values; compare them with the original table.
- **Limit:** a save into a linked or network folder is refused, and no file is replaced.

### LaTeX

Writes an Equation as LaTeX.

1. Point inside the Equation and click LaTeX.

- A card appears under Others; its Request Details shows the LaTeX with a preview and Copy LaTeX.
- **Sent:** the Equation's image with the source the request needs, and after the full parsing its parsed text.

### Export Data

Reads a Table into data.

1. Point inside the Table and click Export Data.

- A card appears under Others; its Request Details shows the table with Save CSV and Save JSON.
- **Sent:** the Table's image cut from the page, with the source the request needs.

### Capture Area

Asks about any rectangle of a page.

1. Click Capture Area in the left panel. It works as soon as the page is visible, also while Background Parsing runs.
2. Drag across one page, or click two opposite corners. Escape cancels.
3. Click Ask, check the preview and type your question; or click Copy Image.

- Open Selected Source in Request Details to see the image again. View Source outlines the place on the page.
- Deleting the card removes its image.
- **Sent:** Ask sends your question and the image of the rectangle.

## 7. Answers and notes in Answers & Notes

Only Ask Whole Paper, Continue Conversation, New Conversation, Continue Research and Retry send anything here; a request may add one more request with more source from the same PDF.

### Ask Whole Paper

Asks your AI about the whole paper.

1. Click Ask Whole Paper in the left panel, or press Ctrl+Shift+A.
2. Type your question and press Enter.

- The answer comes under Explanation.
- Name a Figure or Table by its number to include its image in the first request after the full parsing.
- **Sent:** your question and the text of every page: the parsed text when ready, else the PDF's own text.
- **Limit:** it is refused where a page has no readable text, an image cannot be identified, or pages and images together are more than 48. Use Capture Area for a smaller source.

### Request Details

Shows a card's record in the answer window.

1. Choose Summary, Explanation, Translate, Notes or Others above the list, or type in Search Answers and Notes.
2. Click an answer card to open it. Click the same card to close the window without moving the PDF. Click a different answer to switch within the window.
3. Shift-click a card or press Shift+Enter on it to read its answer without moving the PDF. Use the list in the window header to switch between available answers.
4. Use the Back and Forward arrows beside Close to revisit the answers and notes you opened, without moving the PDF. The last 50 visits stay available until you change papers or exit.

- Clicking the card itself also previews its location when it has one. A whole-paper card leaves your page in place.
- View Source takes you to the source. On a whole-paper answer, choose a numbered page link to inspect that citation. Use Back to return to your reading position.
- When a saved image is available, choose Enlarge Source to inspect it and Back to Answer to return. Enlargement uses the same image.
- The card and its window name the model that runs the request. A change in AI Settings holds for later requests.
- Copy Markdown, on a completed Explanation, Summary or Translate answer, copies it with its Sources list.

### Notes

Lists your notes and highlights in page order.

1. Click Notes above the list.
2. Choose All, Written Notes, Manual Highlights or Auto Highlights.

### Export Notes

Saves your written notes and bookmarked pages as text.

1. Under Notes, click Export Notes.
2. Check the preview, then click Copy Text or Save TXT.

- Selected passages and AI answers are not added.

### Sources

Shows where an answer's statements come from.

1. Click the folded line under the answer, such as Sources (5) · 1 to Check, or a number such as [1].
2. Click a line or number to jump to its place in the PDF.

- Each line gives the number, kind and page, such as [1] Figure 7 · p. 4, and the start of its quotation.
- Check in the Paper means the Reader could not match the AI's quotation to that page's text: open the page and check it.
- An answer is held for this cause only when none of its sources matched; a cited Figure or Table image counts as matched.

### Continue Conversation

Asks a follow-up on the same source.

1. In Request Details, click Continue Conversation, or New Conversation on a note or highlight.
2. Type your question and press Enter.

- Continue Research, shown when an answer reports missing source, asks the AI to look further.
- Answers and their sources are kept apart from the parsing data. After you clear it or parse again, a follow-up finds its source again by the text; where that text has changed, the answer says so.
- **Sent:** your question with the earlier turns, answer or note and that record's source; for the paper's Summary, every page's text.
- **If it stops:** at Start a New Conversation, click New Conversation.

### Delete Card

Removes a card, a turn or a conversation.

1. Choose Delete at the bottom right of the card. For a conversation this deletes the whole conversation. In the answer window, choose Delete Card, Delete Turn or Delete Conversation as appropriate.

- It asks once where text would be lost; a failed, held or canceled card goes at once.

### Retry

Sends a failed or stopped request again.

1. Open the card and read the reason.
2. Do what the reason says; if it names the runtime, check AI Settings.
3. Click Retry. It uses your current settings and updates the same card.

- A failed Paper Summary has no Retry: use Make Paper Summary, or Retry Paper Summary where it stands.
- Where later turns depend on the old result, start a new conversation.
- Cancel requests a stop. Wait for Request Stopped. While a stop is unconfirmed, AI requests are paused: close the Reader and open it again.
- **Sent:** a new request to the selected AI provider, which may incur a charge.
- **If it stops:** where the reading records could not be saved, the reason says whether the disk is full, another program is using the file or the file is read-only. The Reader's data folder is `%APPDATA%\YANG Paper Reader`.

### Reset

Clears this paper's reading records.

1. Click Reset, beside the Answers & Notes title, then Reset Reading Records.

- What it keeps is in NOTICE.txt, item 5.
- **If it stops:** read the reason in the footer and try again.

## 8. Auto Highlight

### Auto Highlight

Marks passages in the colors of Novelty, Methods and Results.

1. After the full parsing, click Auto Highlight in the reading toolbar.
2. For one more pass, click Add Highlights beside it.
3. To remove them, click Delete Auto Highlight and confirm.

- Up to three passes mark up to 30 passages, each with a card marked Auto under Notes.
- A passage the Reader could not match to its page's parsed text or original PDF text is not placed; Workspace lists it by page.
- Cancel Highlight stops a pass and keeps saved highlights.
- **Sent:** each pass sends the full parsed text of the paper; the first click runs up to three passes, Add Highlights one.
- **If it stops:** read the reason in the footer or Workspace, then click Auto Highlight or Add Highlights again.

## 9. HTML Overview

### Make HTML Overview

Saves the paper's overview as an HTML page.

1. After Background Parsing finishes, click HTML Overview.
2. Choose the export folder and check the paper folder name.
3. Click Make HTML Overview.

- It holds the paper information, contents, figures, tables, equations and the newest completed Paper Summary.
- That Paper Summary names the AI runtime and model that wrote it: check it against the paper.
- **Sent:** nothing; the export works offline and makes no AI request.
- **If it stops:** if the folder is unavailable, use Choose Folder; if parsing stopped, use Retry Parsing in Workspace.

## 10. AI Settings, General Settings, Help & About, Workspace and Parsing Data

These send nothing unless a point below says so.

### AI Settings

Chooses the AI program, model and answer language.

1. Open Settings and choose AI Settings.
2. Choose the Runtime, Model, Effort and Answer Language.
3. Click Save.

- At startup, the Reader checks the installed programs, accounts and model lists. Without saved settings it chooses the newest available GPT Sol, then Claude Sonnet, then Gemini Neon. Flash models are excluded.
- Connected means the program passed the version, account and model list checks. It does not guarantee access to every model.
- Reopen AI Settings after you update a program to refresh its models and effort levels.
- **If it stops:** if the runtime is Unavailable, install or update Claude Code, Codex or Gemini (Antigravity CLI) (INSTALL_GUIDE.md, section 2) and sign in. If a request reports a sign-in error, sign in to that program again with the account you intend to use.

### General Settings

Set the text size, window sizes, automatic summary, highlight color and automatic AI discrepancy review.

1. Open Settings and choose General Settings.
2. Set the text size from 80 to 120 percent with Smaller and Larger, or Original Size.
3. Turn Start Paper Summary Automatically on or off.
4. Choose the Default Highlight Color.
5. Turn Review OCR Discrepancies Automatically with AI on or off (on by default).
6. In Default Window Sizes, enter the width and height for the Reader or answer window. Choose Save and Apply. Restore Size reapplies those dimensions.

The answer window starts at 780 pixels high where space permits. The Reader starts at 1760 × 960 when space permits. The left and right panels start at 330 and 420 pixels at the original text size. On smaller screens, use the pane switcher to bring Answers & Notes back into view.

- Each choice is kept on this PC.
- Start Background Parsing runs local OCR on this PC for the open PDF after you cleared its parsing data.
- **Sent:** turning Start Paper Summary Automatically on starts the open paper's Paper Summary where none was tried, or its Summary Update.
- **Sent:** with Review OCR Discrepancies Automatically with AI on, fresh local OCR sends bounded original PDF image crops with their local OCR text and any PDF text-layer excerpt for up to 32 detected discrepancies (at most 2 batches of 16) to the runtime chosen in AI Settings. After an update from an earlier version (0.2.0 to 0.2.7), a paper parsed by that version is parsed again when you open it and reviewed the same way. Turning the switch off ends automatic checks, including one not yet finished; the manual actions in Workspace and Parsed Text stay available.

### Help & About

Holds the Guide, the FAQ and About.

1. Click Help & About, at the top right.

- In the Guide and the FAQ, opening one topic closes the one that was open.
- Limits and What to Check, under Getting Started, says what parsing and the AI can get wrong and what to check.
- About names the product, version and developer; the homepage, https://hhyang95.com, opens in your web browser.

### Workspace

Shows the work on the open paper.

1. Click the status at the left of the footer.

- It lists Background Parsing (local OCR on this PC), AI Discrepancy Review, Request Queue, Automatic Summary Update, Highlight Passes and Auto Highlight.
- After clearing parsing data for the open PDF, click Start Background Parsing in Workspace or General Settings.
- While AI Discrepancy Review runs, click Stop AI Review to stop it; when a review cap is reached, click Review Remaining Discrepancies to review the next group.
- **Sent:** Start AI Review, Retry AI Review and Review Remaining Discrepancies each send up to 2 batches of 16 discrepancy crops with their text per click, also while the automatic switch is off.
- **Sent:** after Retry Parsing or Start Background Parsing completes, automatic AI discrepancy review (when on) and Automatic Summary Update (when on) run in order; the lookup of section 1 may run again.
- **If it stops:** at Parsing Needs Attention, read the reason in Workspace and click Retry Parsing.

### Parsing Data

Clears local OCR parsing data and AI discrepancy review data kept on your PC.

1. Open Settings and choose Parsing Data.
2. Choose Clear Current PDF, Clear Selected or Clear All Parsing Data.

- Original PDFs, notes, answers and conversations stay. You can restart parsing in Workspace or General Settings, or reopen the PDF.
- **If it stops:** if parsing or assistance is still active, wait, then clear again.
