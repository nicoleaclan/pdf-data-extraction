# PDF Data Extraction Tool

Extract structured data from PDF files and export the results to Excel (.xlsx) using Python.

This script is designed for text-based PDFs (such as statements or reports) and uses pdfplumber and PyPDF2 to extract text, apply regex-based parsing, normalize numeric values, and generate clean Excel outputs.

---

## Features

- Extracts text from PDFs using pdfplumber and PyPDF2
- Regex-based data parsing
- Normalizes numeric values (e.g. (1,234.56) → -1234.56)
- Exports extracted data to Excel (.xlsx)
- Originally developed in Google Colab, but can be run locally

---

## Requirements

- Python 3.8 or higher

Python libraries:
- pdfplumber
- PyPDF2
- pandas
- openpyxl

---

## Installation

### 1. Clone the repository
```bash
git clone https://github.com/your-username/pdf-data-extraction.git
cd pdf-data-extraction
```

### 2. Install Python dependencies
```bash
pip install pdfplumber PyPDF2 pandas openpyxl
```

Note:
The original script contains Google Colab-specific commands (e.g. `!pip install`, `google.colab.files`).
These should be removed or ignored when running the script locally.

---

## Usage

1. Place the PDF file in the project directory.
2. Update the input PDF filename in the script if required.
3. Run the script:
```bash
python pdf_data_extraction.py
```

The script will:
- Read the PDF
- Extract text content
- Parse values using regex rules
- Export the results to an Excel (.xlsx) file

---

## Output

The generated Excel file contains structured and cleaned data extracted from the PDF.

Numeric values are normalized automatically:
- (1,234.56) → -1234.56
- 1,234.56 → 1234.56

---

## Notes & Limitations

- Works best with text-based PDFs (not scanned images)
- Regex patterns may need adjustment for different document formats
- Complex or multi-column layouts may require customization
- For scanned PDFs, OCR is not included

---

## License

MIT License
