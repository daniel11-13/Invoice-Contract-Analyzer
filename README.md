# ============================================
# 10 — Invoice & Contract Analyzer
# Archivo: 10-invoice-analyzer/README.md
# ============================================

# DocLens AI — Invoice & Contract Analyzer

Extracts key data from invoices and contracts using AI — amounts, dates,
parties, risk flags and line items. Exports full PDF reports.

## Stack
Python · Claude API · PyMuPDF · pytesseract · FastAPI · ReportLab · Hetzner

## Setup
```bash
pip install -r requirements.txt
apt-get install tesseract-ocr
cp .env.example .env
uvicorn app:app --reload
```

## Key Challenge
Long contracts had 43% detection rate for buried clauses. Two-pass extraction
(keyword pre-filter + LLM analysis on relevant pages only) raised it to 96%.

## Author
Daniel Cadena · AI Automation Developer · Medellín, Colombia
Open to Remote — US/EU · Danielcadena98@hotmail.com

---
