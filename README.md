# PDF Guard — demo test samples

This repository holds **safe, inert test PDFs** used to demonstrate [PDF Guard](https://example.invalid),
an on-device PDF malware and phishing scanner.

> ⚠️ **These files are harmless imitations for a security demonstration.**
> They are built to *look* like real attacks so a scanner has something to catch, but **none can harm a
> computer**. The "program" inside is a 3-byte fake header, the launch commands only write a harmless
> text file or open Calculator (and the PDF reader prompts first), the exploit file carries pattern
> *fingerprints* with no working exploit, and the phishing file links to a dead `*.invalid` address.
> They are **not** malware and contain no working payload.

See [`test/`](test/) for the files and [`test/README.md`](test/README.md) for the full demo script.

## Quick use
1. Download the files in [`test/`](test/).
2. Without PDF Guard: open them in Adobe Reader to see what an unprotected PC does.
3. With the PDF Guard extension: downloads are stopped before saving, with a warning and a reason.

Your antivirus may flag these on download — that is expected for files that imitate attacks.
