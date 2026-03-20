# ANPR Project - Car Number Plate Extraction System

This project implements a simple Automatic Number Plate Recognition (ANPR) pipeline based on the required assignment flow:

**Detection → Alignment → OCR → Validation → Temporal → Save**

## Features
- Captures frames from a webcam
- Detects a likely number plate region
- Aligns the plate using perspective correction
- Reads plate text using Tesseract OCR
- Validates OCR output using plate patterns
- Confirms plate text after multiple observations
- Saves confirmed plates into `data/plates.csv`

## Project Structure
```text
anpr-project/
├── readme.md
├── requirements.txt
├── src/
│   ├── camera.py
│   ├── detect.py
│   ├── align.py
│   ├── ocr.py
│   ├── validate.py
│   ├── temporal.py
│   ├── storage.py
│   └── main.py
├── data/
│   ├── plates.csv
│   └── captures/
└── screenshots/
    ├── detection.png
    ├── alignment.png
    └── ocr.png
```

## Requirements

Install dependencies with:

```bash
pip install -r requirements.txt
```

> Also make sure [Tesseract OCR](https://github.com/UB-Mannheim/tesseract/wiki) is installed on your system.
> On Windows, update the path in `src/ocr.py` if needed:
> ```python
> pytesseract.pytesseract.tesseract_cmd = r"C:\Program Files\Tesseract-OCR\tesseract.exe"
> ```

## Usage

Run the main script from the `src/` directory:

```bash
cd src
python main.py
```

### Controls
| Key | Action |
|-----|--------|
| `s` | Save debug screenshots to `screenshots/` |
| `q` | Quit |

## Supported Plate Formats

The system validates OCR output against standard regional patterns using Regular Expressions. Currently supported formats in `src/validate.py`:

- `[A-Z]{3}[0-9]{3}[A-Z]?` — e.g., **RAB123A** or **RAB123**
- `[A-Z]{2}[0-9]{3}[A-Z]{2}` — e.g., **RA123BC**

You can add new regional formats by appending to the `PLATE_PATTERNS` list in `src/validate.py`.

## Sample Screenshots

### 1. Plate Detection
![Plate Detection](screenshots/detection.png)

### 2. Plate Alignment
*When a plate is confirmed, its cropped image is automatically saved to `data/captures/`.*

![Aligned Plate](screenshots/alignment.png)

### 3. OCR Pre-processing
![OCR Process](screenshots/ocr.png)
