<div align="center">

# 🧰 Python Tools

A small collection of practical Python scripts I use day to day: compress whole folders of PDFs, encrypt them, and a couple of fun desktop helpers. Easy to read and easy to adapt.

![Python](https://img.shields.io/badge/Python_3-0d1117?style=flat-square&logo=python&logoColor=ffd43b)
![Ghostscript](https://img.shields.io/badge/Ghostscript-0d1117?style=flat-square)
![License](https://img.shields.io/github/license/Voldwyce/Python-Tools?style=flat-square&color=a371f7)

</div>

## Tools

| Script | What it does |
|---|---|
| [`Pdf's/pdf_compressor.py`](./Pdf's/pdf_compressor.py) | Compresses one PDF with Ghostscript (levels 0–4), with optional output path, backup and open-when-done |
| [`Pdf's/pdf_folder_compressor.py`](./Pdf's/pdf_folder_compressor.py) | Batch version: compresses every PDF in a folder and moves the originals to a backup folder |
| [`Pdf's/pdf_encrypt.py`](./Pdf's/pdf_encrypt.py) | Interactive PDF encrypt / decrypt with owner and user passwords (pikepdf) |
| [`Fun/qotd.py`](./Fun/qotd.py) | Prints a quote of the day |
| [`Fun/water_reminder.pyw`](./Fun/water_reminder.pyw) | Small Tkinter app that sends desktop notifications to drink water |

## Requirements

- Python 3
- [Ghostscript](https://www.ghostscript.com/) on your `PATH` (for the compressors)
- `pip install pikepdf plyer`

## Usage

```bash
# compress one file (overwrites it unless you pass -o)
python "Pdf's/pdf_compressor.py" report.pdf -c 3 -b

# compress a whole folder: input, output, and backup folders
python "Pdf's/pdf_folder_compressor.py" pdfIn pdfOut pdfBackup -c 2

# encrypt or decrypt, follow the prompts
python "Pdf's/pdf_encrypt.py"
```

Compression levels go from `0` (best quality) to `4` (smallest file). The default is `2`.

## Notes

Free to use and modify. A mention is appreciated, and ideas or pull requests are welcome.
