# Third-Party Licenses

ChoirNote is built with the following software and resources. Thank you to their authors.

## In the app

- **Verovio** (music engraving) — LGPL-3.0 — https://www.verovio.org — included unmodified as a separate file (`vendor/verovio-toolkit-wasm.js`) that can be replaced with another build.
- **lamejs** (`@breezystack/lamejs`, MP3 encoding) — LGPL-3.0 — https://github.com/breezystack/lamejs — included unmodified as a separate file (`vendor/lamejs.iife.js`).
- **mp4-muxer** (MP4 files) — MIT — https://github.com/Vanilagy/mp4-muxer
- **PDF.js** (`pdfjs-dist`, opening PDF files on the device) — Apache-2.0 — https://github.com/mozilla/pdf.js — with its picture decoders OpenJPEG (BSD-2-Clause), a JBIG2 decoder from PDFium (BSD-3-Clause) and qcms (MIT), and the character maps and standard fonts it ships with, each under its own licence.
- **Capacitor** and its App, Filesystem, Haptics, Screen Orientation and Share plugins (Android shell) — MIT — https://capacitorjs.com
- **@capacitor-community/admob** (showing advertisements) — MIT — https://github.com/capacitor-community/admob
- **Google Mobile Ads SDK** and **User Messaging Platform SDK** (advertisements and the consent form) — provided by Google under its own terms — https://developers.google.com/admob/terms
- **Salamander Grand Piano V3** (piano samples) by Alexander Holm — CC BY 3.0 — https://creativecommons.org/licenses/by/3.0/ — a subset of the samples, converted to MP3.
- **Tinos** (the letters of the words in the score) by The Tinos Project Authors — SIL Open Font License 1.1 — https://github.com/googlefonts/tinos — included unmodified.
- **Sample piece**: a chorale harmonisation by J. S. Bach (public domain).
- **Library**: about 145 hymns converted by the developer from **Open Hymnal** (http://openhymnal.org), which describes them as public domain under the law of the United States. Only hymns whose words, music and setting are dated 1900 or earlier were taken. Each song shows its own credits in the app. See the Copyright Policy.

Video and sound encoding (H.264, AAC, Opus) is done by the encoders built into the device; the app does not ship them.

## In the recognition server

- **homr** (optical music recognition, including its model weights) — AGPL-3.0 — https://github.com/liebharc/homr — used unmodified, run as a separate program.
- **music21** (reading MusicXML) — BSD-3-Clause — https://github.com/cuthbertLab/music21
- **RapidOCR** and the PP-OCR text models (reading lyrics) — Apache-2.0 — https://github.com/RapidAI/RapidOCR
- **ONNX Runtime** — MIT — https://onnxruntime.ai
- **Pillow** (reading pictures) — MIT-CMU — https://python-pillow.org
- **OpenCV** (`opencv-python-headless`) — Apache-2.0 — https://opencv.org
- **NumPy** — BSD-3-Clause — https://numpy.org
- **FastAPI**, **Uvicorn**, **python-multipart** — MIT / BSD-3-Clause / Apache-2.0
- Further Python packages installed as dependencies of the above, each under its own licence.
