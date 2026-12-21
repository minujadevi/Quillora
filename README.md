# Quillora

Quillora (pronounced **KWIL-or-uh**) combines *quill* and *aurora*: writing that sparks ideas. It is an Electron desktop editor for writing and development.

## Run from source

```powershell
npm install
npm start
```

## Build the Windows installer

```powershell
npm run dist
```

The installer and unpacked application are written to `dist\`. The app uses the Quillora logo
from `build\icon.png` and `build\icon.ico`.

## Build the macOS disk image

Run this on macOS with Node.js and npm installed:

```bash
npm ci
npm run dist:mac
```

The `.dmg` package is written to `dist/`. macOS uses `build/icon.icns`; Windows uses
`build/icon.ico`; Linux uses `build/icon.png`.

## Build the Ubuntu / Debian package

Run this on Ubuntu or Debian with Node.js and npm installed:

```bash
npm ci
npm run dist:linux
```

The `.deb` package is written to `dist/`.

## Build the Android AI companion

The separate `mobile-ai` project packages Quillora AI Chat for Android with English-default/Tanglish replies, draft grammar correction, and image explanation. It uses a Gemini API key entered by the user; the key is stored in Android secure storage and is not embedded in the APK.

Build the debug APK on a machine with Java 21 and Android SDK platform 36 installed. Gradle can download the required build-tools packages:

```powershell
cd mobile-ai
npm install
npm test
npm run build
npx cap sync android
cd android
.\gradlew.bat assembleDebug
```

The APK is written to `mobile-ai/android/app/build/outputs/apk/debug/app-debug.apk`.

## Included features

- Plain text, rich text, Markdown, code, CSV, and Tracker editing
- Open any file extension using the default All Files picker; unknown and binary files are shown as text, but saving them may change their original format
- Click a pasted Rich Text image to select it, then press Delete or Backspace to remove it
- Paste images into Markdown or Plain Text to insert a Markdown-compatible image reference
- View PDF pages in-app; open `.docx` Word files as readable, editable Rich Text and save changes back to `.docx`
- Apply text color to selected text in Rich Text, Markdown, and Plain Text, including multiple selections. Plain Text colors are saved as Quillora session styling and are not written into `.txt` files.
- Use Settings switches to choose Quillora or the system app for PDF and Word files, enable or disable activity panels, and choose which Quillora Tools groups are available
- Adjust AI Chat text size and chat history from its Settings panel; use the wider sidebar composer to copy messages, paste clipboard text, and view two-sided chat bubbles with local timestamps
- Paste, drop, or choose PNG, JPEG, WebP, AVIF, BMP, GIF, or TIFF images for local OCR on Windows, macOS, and Linux
- Todo and Tracker panels, including side-by-side Tracker editing
- HTML and PDF export
- New York and India clocks with optional seconds
- Enable/disable the world clock independently from the local-date display, and choose whether to show seconds; clock settings remain accessible when the clock is off
- Explain selected words, phrases, or sentences with dictionary, Wiktionary, Wikipedia, and a configured AI provider
- Gemini AI Chat with locally saved, individually selectable/deletable/editable conversations, selected-chat highlighting, adjustable text size, English-default/Tanglish reply toggle, per-message language requests, draft grammar correction, per-message copy, clipboard paste, and retry/continue after quota limits; editing a sent message removes stale replies, regenerates the answer, and explains grammar issues in the response language
- Extract text from images with local OCR; Windows uses installed languages with a bundled English fallback, while macOS/Linux include English; copy the result or insert it into the editor
- Test JavaScript regular expressions in an isolated worker with match indices, capture groups, and a timeout
- Check text/background color pairs against WCAG AA and AAA contrast targets, preview them, and copy CSS colors
- Generate CSS linear gradients with live color and angle controls
- Query nested JSON with JSONPath properties, quoted keys, indexes, unions, slices, wildcards, and recursive descent
- Compare `.env` files locally with added/removed/changed variables; values are hidden by default
- Build and validate five-field cron expressions with the Cron Expression Builder
- Open the Quillora Tools hub from the top bar for quick access to formatters, converters, OCR, regex, JSONPath, contrast, and other developer utilities
- Choose whether pinned documents appear in the tab strip, sidebar, or both; bulk pin/unpin selections using sidebar checkboxes
- Open AI Chat and pinned documents directly from the activity sidebar
- Colorful blue/cyan/violet light and dark themes with improved header and tab text contrast
- Resizable side-by-side editing, a resizable activity sidebar, and a two-tier Quillora workspace header
- Wrap-on-small-windows toolbars with actions kept visible rather than collapsed out of sight
- UTF-8-safe Base64 conversion and JSON validation from the Utilities menu or command palette
- Remove empty lines from a selection or the current document
- Numbered-list formatting in Rich Text and plain/code editors
- Adjustable sidebar width with keyboard-accessible controls
- AI Chat stays docked in the activity sidebar, with the prompt composer anchored below the conversation
- Find and Replace matches plain-text bold and italic characters across their styled Unicode forms
- Always-visible tab close buttons while dragging tabs or scrolling the tab strip
- Pinned tabs appear in the sidebar instead of the top tab strip; clicking one opens that document
- Compact previous/next arrows in the status bar switch between open text documents
- Toggle the local title-bar date separately from the world clock in Settings > Clock & Time

Image OCR stays on your device: Windows uses the OCR languages installed for the current user, while macOS/Linux use bundled English data. Word import/export preserves common bold and italic formatting; advanced Word layout features may not round-trip exactly. PDF tabs are view-only.

Gemini chat, explanations, and image analysis send the relevant prompt or image to Google and are subject to Google AI Studio Free Tier quotas; usage is not unlimited.

The full editor remains a desktop app for Windows, macOS, and Linux. Android support is a separate AI-only companion; it does not include editor features or device sync.
