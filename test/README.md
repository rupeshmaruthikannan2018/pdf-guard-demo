# PDF Guard — live demo

Safe test PDFs that show, in under 5 minutes, what PDF Guard stops that your browser and antivirus
do not. All are **harmless imitations**: built to look like real attacks so the scanner has something
to catch, but none can harm a computer.

| File | What it does | Score |
|---|---|---|
| `PDF-Guard-DEMO-open-me.pdf` | Looks like a plain document, but **opens a website by itself** when you open it (Adobe asks first — click Allow) | 100 — Dangerous |
| `PDF-Guard-DEMO-drops-a-file.pdf` | Same idea — looks ordinary, **opens a website on its own**. (It also carries a blocked command that older readers would run.) | 100 — Dangerous |
| `PDF-Guard-DEMO-phishing.pdf` | A **"click to view / sign in"** lure to a fake site — the #1 real PDF attack, and antivirus misses it | 85 — Dangerous |
| `PDF-Guard-DEMO-exploit-pattern.pdf` | A **silent exploit** pattern — nothing visible happens; a real one would own the machine invisibly | 80 — Dangerous |
| `PDF-Guard-DEMO-GUIDE.pdf` | The printable demo instructions (not an attack) | 0 — Safe |

---

## The live side-by-side (the demo that lands)

Set up two Edge windows next to each other:

- **LEFT = "Normal PC"** — PDF Guard extension **OFF** (`edge://extensions` → toggle off).
- **RIGHT = "Protected PC"** — PDF Guard extension **ON** (Developer mode → Load unpacked → the `extension` folder).

For each file, **open/download it in LEFT, then in RIGHT**, so the audience sees the two outcomes side by side.

### 1. The "it acts on its own" file  (start here)
- **LEFT:** download it, then open it in Adobe Reader. Adobe asks *"this document is trying to connect to example.com — Allow?"*. Click **Allow** → **a website opens by itself**. Say: *"I only opened a document, and it opened a website on its own. That could just as easily have been a phishing or malware site."*
- **RIGHT:** **stopped before it saves**, red warning tab, score **100**. It never gets to open.

### 2. The phishing file
- **LEFT:** opens as a normal-looking "sign in to view this document" page. Say: *"No warning anywhere. Your antivirus is silent. Would your colleague type their password here?"*
- **RIGHT:** **stopped**, warning tab, score **85** — "looks like a lure that sends you to one website / asks you to sign in."

### 3. The exploit file
- **LEFT:** opens as a plain page — **nothing visible happens**. Say: *"This is the scary one. A real version would have taken over the reader right now, silently, with no sign at all."*
- **RIGHT:** **stopped**, warning tab, score **80**. Open the report: it lists the **hidden attack code** the reader ignored.

### The closing line
> *"Same files, same clicks. On the left they act, lure, or hide. On the right, every one is caught before it opens — and PDF Guard tells you exactly why."*

Optional finish: on the RIGHT warning tab, click **Clean a copy** → the cleaned PDF still opens but scores 0. "And if you really need the file, here's a safe version."

---

## Notes so the demo doesn't trip
- **Delete old copies** of these files from Downloads before you start, or the browser renames them `(1)`.
- The **open-a-website** action needs **Adobe Reader** (it shows the "Allow?" prompt). Edge/Chrome's built-in viewer won't run it. The phishing page shows everywhere.
- For the **RIGHT (stopped)** side to work, download the files from a **normal web link or the local demo-site** — not GitHub's Download button. GitHub hands the file as a one-time `blob:` link that no extension can read, so PDF Guard shows "couldn't be checked" instead of stopping it.
- Your antivirus may flag these on download — that's expected, and a good talking point ("even these inert samples look dangerous").

## Sharing & antivirus
- **Share by download link, not email.** Gmail and Outlook scan attachments and will **strip or reject** these files. Give your peer the GitHub repo and have them use **Code → Download ZIP**.
- **The browser will NOT block the PDF download itself** — browsers don't look inside PDFs. That's the whole gap PDF Guard fills.
- **Antivirus may quarantine them on download.** If it blocks the demo, add a temporary Defender exclusion for the download folder, then remove it afterwards.

## Honest limits (and why these are safe)
- The open-a-website action is the real `app.launchURL` technique; Adobe **prompts** first, and it opens a harmless page (`example.com`). The files also carry a `/Launch` command (open Calculator / write a file) that **modern Adobe blocks** — so don't rely on that firing.
- The exploit file carries exploit **fingerprints** only — there is no working exploit, so it harms nothing.
- The phishing file links to a dead `*.invalid` test address, not a real site.
- The embedded "setup.exe" is a 3-byte fake header with no code.

**Never put a real malicious file on GitHub or anywhere else.** These are deliberately inert.

## Rebuild
```
.venv/Scripts/python tools/make_demo_sample.py     # open-me and drops-a-file
.venv/Scripts/python tools/make_demo_guide_pdf.py  # the guide PDF (needs reportlab)
```
The phishing and exploit files are copies of the project's `demo-test-pdfs/15` and `/08`.
