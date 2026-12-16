<h1 align="center">Folio</h1>
<p align="center"><b>A fast, free PDF toolkit for Windows and Android.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.3-0f766e?style=flat-square" />
  <img src="https://img.shields.io/badge/React-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Windows-Electron-47848F?style=flat-square&logo=electron&logoColor=white" />
  <img src="https://img.shields.io/badge/Android-Capacitor-119EFF?style=flat-square&logo=capacitor&logoColor=white" />
</p>

## Features
- **Merge, organize and split** PDFs, with drag-to-reorder pages
- **Watermark and page numbering**
- **Optimize** files (lossless)
- **PDF to Word** and **Word to PDF**
- **Document scanning** (Android only)

## Architecture
One React + TypeScript codebase. Electron wraps it for Windows, Capacitor for Android. PDF work runs on-device with `pdf-lib` and `pdf.js`, so files are not uploaded anywhere.

- Android save: files go through the system share sheet ("Save to Files" etc.).
- The APK is a debug build. A Play Store release needs a signing key.
- Windows installer is unsigned, so SmartScreen will warn on first run.

## Honest limits
- Optimize is lossless only; it does not recompress images.
- PDF to Word rebuilds text and headings only. Scanned PDFs (no text layer) are rejected.
- Word to PDF reproduces headings, paragraphs and lists, not original fonts or layout.
- Watermark text is limited to Latin characters.

---
Built by [Hope Nkuna](https://github.com/Hopenk21)
