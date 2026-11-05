# SEC 8-K New Product Extraction with a Local LLM

CAP5619 Assignment 2 (Fall 2026). Extracts new product announcements from SEC Form 8-K filings using a local LLM (Ollama) and saves them as a structured CSV.

## Files
| File | What it is |
|---|---|
| `sec_8k_llm_extraction.ipynb` | Full pipeline: EDGAR download → preprocessing → LLM NER extraction → CSV |
| `new_products.csv` | Output: `company_name, stock_name, filing_time, new_product, product_description` |
| `new_products_table.txt` | Same output as a pipe-delimited table |
| `llm_raw_responses.jsonl` | Raw LLM replies (for auditing) |
| `report.pdf` | 1–2 page methodology report |

## How to run
```bash
pip install -r requirements.txt
ollama run llama3.2           # pulls the model; change model_name in the notebook to use another
ollama serve                 # if the Ollama app isn't already running
jupyter notebook sec_8k_llm_extraction.ipynb
```
Run all cells. The notebook stops once it has 100 product rows.

## Data sources
- `https://www.sec.gov/files/company_tickers.json`: ticker → CIK
- `https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK={cik}&type=8-K&count={count}&output=atom`: 8-K list per company
