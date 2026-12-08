PRODUCTION TRACKER - VERSION 3

INSTALLATION
1. Upload the CONTENTS of this folder to the ROOT of a public GitHub repository.
2. In Settings > Pages, choose Deploy from a branch, branch main, folder /(root).
3. Open the resulting HTTPS URL in Safari on iPhone.
4. In Safari use Share > Add to Home Screen.

FEATURES
- Camera-first registration flow.
- OCR of printed notes in the browser using Tesseract.js (Spanish and English language data).
- Extracts note number after ENGLOBE, numeric MODEL code, and L-x ARTICLE code.
- Attempts to detect shoe sizes 34-42 and quantities in the row directly below.
- Review and edit extracted header values and completed quantities before saving.
- Local IndexedDB storage for notes and photographs.
- Daily production PDF with columns NOTA, MODELO, ARTICULO, NUMERO, PARES and a daily total.
- Daily history.

IMPORTANT OCR / PRIVACY NOTES
The photo is processed in the browser and is not uploaded to an application server. Tesseract.js and its language data are loaded from jsDelivr the first time, so an internet connection is required for OCR to initialize. The app data itself is stored locally in the browser on the iPhone. The OCR parser is designed around the supplied printed-note example, but different layouts or poor photos can produce errors. Always verify the extracted values before saving. This is an initial OCR implementation, not a guarantee of perfect recognition.

DATA SAFETY
Records are stored in Safari's local website storage (IndexedDB). Clearing website data, deleting the app/browser data, or losing the device can erase records. Export/save daily PDFs as backups. No cloud backup or database restore is included.
