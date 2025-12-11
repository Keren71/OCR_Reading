# Printed Text Scanner – PyQt5 + PyTesseract

A lightweight GUI application for scanning printed text using PyTesseract integrated with PyQt5 and OpenCV.

## ✨ Features

- Modern PyQt5 interface
- Load images from disk
- Live camera preview + frame capture
- ROI selection (click + drag)
- OCR on full image or ROI
- Image preprocessing for better accuracy
- Overlay visualization (bounding boxes + recognized text)
- Extracted text displayed inside the app

## 📦 Requirements

Install dependencies:

```bash
pip install pyqt5 opencv-python pytesseract pillow numpy
```

## 🔧 Tesseract Installation

You must install Tesseract OCR:

- **Windows**: Install from the official page and set the tesseract.exe path.
- **macOS**: `brew install tesseract`
- **Linux (Ubuntu/Debian)**: `sudo apt install tesseract-ocr`

## ▶️ Run the App

```bash
python ocr_gui_pyqt5_app.py
```
