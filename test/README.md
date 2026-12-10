# PDF Guard — live demo

Three safe test PDFs that show, in under 5 minutes, what PDF Guard stops that your browser and
antivirus do not. All three are **harmless imitations**: built to look like real attacks so the
scanner has something to catch, but none can harm a computer.

| File | The scare | Score |
|---|---|---|
| `PDF-Guard-DEMO-drops-a-file.pdf` | **Creates a file on your Desktop** and opens it in Notepad — the audience sees your computer change by itself | 100 — Dangerous |
| `PDF-Guard-DEMO-open-me.pdf` | Opens the **Windows Calculator** on its own — "it ran a program; that could have been ransomware" | 100 — Dangerous |
| `PDF-Guard-DEMO-phishing.pdf` | A **"click to view / sign in"** lure to a fake site — the #1 real PDF attack, and antivirus misses it | 85 — Dangerous |
| `PDF-Guard-DEMO-exploit-pattern.pdf` | A **silent exploit** pattern — no pop-up, no prompt; a real one would own the machine invisibly | 80 — Dangerous |

---

## The live side-by-side (the demo that lands)

Set up two Edge windows next to each other:

- **LEFT = "Normal PC"** — PDF Guard extension **OFF** (`edge://extensions` → toggle off).
- **RIGHT = "Protected PC"** — PDF Guard extension **ON** (Developer mode → Load unpacked → the `extension` folder).

Put both on the page that serves these three files. Then, for each file, **download it in LEFT, then in RIGHT**, so the audience sees the two outcomes side by side.

### 1. The "it changed my computer" file  (the strongest one — start here)
- **LEFT:** downloads normally. Open it in Adobe Reader, click **Allow** → a file named **`YOU-WERE-HACKED-demo.txt` appears on the Desktop** and opens in Notepad. Say: *"I just opened a PDF and it created a file on my computer by itself. It could just as easily have deleted or encrypted everything here."*
- **RIGHT:** **stopped before it saves**, red warning tab, score **100**. Nothing is ever written to the Desktop.

### 2. The Calculator file
- **LEFT:** downloads normally. Open it in Adobe Reader, click **Allow** → the **Calculator pops up**. Say: *"A PDF just launched a program. That could have been ransomware."*
- **RIGHT:** **stopped before it saves**, red warning tab, score **100**, reasons listed.

### 3. The phishing file
- **LEFT:** downloads and opens as a normal-looking "sign in to view this document" page. Say: *"No warning anywhere. Your antivirus is silent. Would your colleague type their password here?"*
- **RIGHT:** **stopped**, warning tab, score **85** — "looks like a lure that sends you to one website / asks you to sign in."

### 4. The exploit file
- **LEFT:** opens as a plain page — **nothing visible happens**. Say: *"This is the scary one. A real version just like it would have taken over the reader right now, silently, with no sign at all."*
- **RIGHT:** **stopped**, warning tab, score **80** — PDF Guard saw the exploit pattern the reader ignored.

### The closing line
> *"Same three files, same clicks. On the left they run, lure, or hide. On the right, every one is caught before it opens — and PDF Guard tells you exactly why."*

Optional finish: on the RIGHT warning tab, click **Clean a copy** → the cleaned PDF still opens but scores 0. "And if you really need the file, here's a safe version."

---

## Notes so the demo doesn't trip
- **Delete old copies** of these files from Downloads before you start, or the browser renames them `(1)`.
- The Calculator and the file-drop only happen in **Adobe Reader**, and only if it allows the launch (recent, fully-patched Adobe often blocks it — then nothing visible happens). Edge/Chrome's built-in viewer never runs them. The phishing page shows everywhere.
- Your antivirus may flag these on download — that's expected, and a good talking point ("even these inert samples look dangerous").

## Sharing & antivirus

- **Share by download link, not email.** Gmail and Outlook scan attachments and will **strip or reject**
  these files (they see the launch command and fake exe). Give your peer the GitHub repo and have them
  use **Code &rarr; Download ZIP**, or the per-file **Download raw file** button.
- **The browser will NOT block the PDF download itself.** Browsers don't look inside PDFs — that's the
  whole gap PDF Guard fills. On the LEFT (no extension) all files download normally.
- **Antivirus may quarantine them on download.** Windows Defender can flag the launch/exe patterns. That
  is expected and a good talking point. If it blocks the demo, add a temporary Defender exclusion for the
  download folder before the demo and remove it afterwards.
- **The visible effects need Adobe Reader and depend on it allowing the launch.** The file-drop and
  Calculator only run in Adobe Reader, which prompts first and, if fully patched, may block them entirely.
  Don't rely on them; the phishing page and PDF Guard's own detection work regardless.

## Honest limits (and why these are safe)
- The Calculator file uses the real `/Launch` technique, which Adobe **prompts** for — the viewer must click Allow. A PDF can no longer silently auto-run a real `.exe`; Adobe removed that.
- The exploit file carries exploit **fingerprints** only — there is no working exploit, so it harms nothing.
- The phishing file links to a dead `*.invalid` test address, not a real site.

**Never put a real malicious file on GitHub or anywhere else.** These are deliberately inert.

## Rebuild
```
.venv/Scripts/python tools/make_demo_sample.py   # the Calculator + drops-a-file files
```
The phishing and exploit files are copies of the project's `demo-test-pdfs/15` and `/08`.
