<div align="center">

# 📄 MarkItDown — AI File to Markdown

![Hero banner — illustration](assets/hero-banner.webp)

![Chrome Extension](https://img.shields.io/badge/Chrome-Extension-blue?logo=googlechrome&logoColor=white)
![Manifest V3](https://img.shields.io/badge/Manifest-V3-green)
![Version](https://img.shields.io/badge/Version-1.4.3-blue)
![JavaScript](https://img.shields.io/badge/JavaScript-100%25-yellow?logo=javascript&logoColor=white)
![Privacy](https://img.shields.io/badge/Privacy-100%25%20Local-brightgreen)

> Convert files to Markdown before sending to AI chat — **save ~90% tokens**, keep full context.

> فایل‌ها را پیش از ارسال به چت هوش مصنوعی به مارک‌داون تبدیل کنید — حدود ۹۰٪ توکن کمتر، با حفظ کامل محتوا.

> Dateien vor dem Senden an den KI-Chat in Markdown umwandeln — ca. 90 % Tokens sparen, vollen Kontext behalten.

</div>

---

## ✨ Features

- **Drop & Convert** — Drag any file onto the chat interface
- **Live Preview** — See the markdown before sending
- **Token Counter** — Shows estimated tokens saved
- **One-Click Insert** — Inject markdown directly into chat input
- **OCR for Scanned Files** — Scanned PDFs and images are read with Tesseract.js (fully vendored, works offline)
- **100% Local & Private** — Conversion happens in your browser; files are never uploaded anywhere
- **Dark/Light Theme** — Matches your AI platform

## 📁 Supported Formats

| Format | Extension | Library |
|--------|-----------|---------|
| PDF | `.pdf` | PDF.js (text + OCR fallback for scanned pages) |
| Word | `.docx` | Mammoth.js |
| Excel | `.xlsx`, `.xls` | SheetJS |
| PowerPoint | `.pptx` | XML Parser |
| Images (OCR) | `.png`, `.jpg`, `.jpeg`, `.webp`, `.gif`, `.bmp`, `.tiff` | Tesseract.js |
| CSV | `.csv` | Native |
| Text | `.txt`, `.md`, `.json`, etc. | Native |

## 🤖 Supported Platforms

- ✅ [ChatGPT](https://chatgpt.com)
- ✅ [Claude](https://claude.ai)
- ✅ [Gemini](https://gemini.google.com)
- ✅ [Copilot](https://copilot.microsoft.com)
- ✅ [You.com](https://you.com)
- ✅ [Poe](https://poe.com)
- ✅ [HuggingFace Chat](https://huggingface.co/chat)

## 💡 How It Works

![How it works — illustration](assets/how-it-works.webp)

*Illustration of the workflow — not a screenshot.*

1. Open any AI chat (ChatGPT, Claude, etc.)
2. Click the **📄** floating button (bottom-right)
3. Drop or select a file
4. Preview the converted markdown
5. Click **⚡ Insert to Chat** — done!

## 🚀 Installation

### From Release (Recommended)

1. Download the latest `.zip` from [Releases](https://github.com/Arefmtl/markitdown-extension/releases) (latest: v1.4.3)
2. Unzip it
3. Open Chrome → `chrome://extensions`
4. Enable **Developer mode** (top right)
5. Click **Load unpacked** → Select the extracted folder
6. The 📄 button will appear on supported AI chat pages

### From Source (Developer Mode)

1. Clone this repo:
   ```bash
   git clone https://github.com/Arefmtl/markitdown-extension.git
   ```
2. Open Chrome → `chrome://extensions`
3. Enable **Developer mode** (top right)
4. Click **Load unpacked** → Select the `markitdown-extension` folder
5. The 📄 button will appear on supported AI chat pages

## 📊 Token Savings

| File Type | Original Size | Markdown Size | Savings |
|-----------|--------------|---------------|---------|
| 10-page PDF | ~50 KB | ~5 KB | **90%** |
| Word Document | ~30 KB | ~3 KB | **90%** |
| Excel Spreadsheet | ~20 KB | ~2 KB | **90%** |
| PowerPoint | ~40 KB | ~4 KB | **90%** |

## 🛠️ Tech Stack

- **Manifest V3** Chrome Extension
- **PDF.js** — PDF text extraction
- **Mammoth.js** — DOCX to HTML/Markdown
- **SheetJS** — Excel to CSV/Markdown
- **Tesseract.js** — OCR for scanned PDFs and images (vendored, offline)
- **Pure CSS** — No framework dependencies

## 📁 Project Structure

```
markitdown-extension/
├── manifest.json       # Manifest V3 config (v1.4.3)
├── background.js       # Service worker
├── content.js          # Floating button + file handling + OCR
├── content.css         # Floating button styles
├── converter.html      # Converter page
├── converter.js        # Conversion logic
├── popup.html          # Extension popup
├── popup.js            # Popup logic
├── build-crx.js        # Packaging script
├── icons/              # Extension icons (16/48/128)
├── lib/                # Vendored libraries (PDF.js, Mammoth, SheetJS, Tesseract)
└── docs/               # Update feed + packaged zip
```

## 📝 License

> ⚠️ This repository currently ships **without a LICENSE file**, so the code is all rights reserved by default. The previous README said "MIT" — to make that official, add a `LICENSE` file with the MIT text.

## 🤝 Contributing

Contributions welcome! Open an issue or submit a PR.

---

**Made with ❤️ by [Aref](https://github.com/Arefmtl)**
