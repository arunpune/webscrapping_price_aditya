# Quick start

- Create venv and install deps:
  - py -m venv .venv && .\.venv\Scripts\Activate.ps1
  - pip install -r requirements.txt
  - python -m playwright install chromium

- Run scraper (headless Chrome):
  - python scrape_uprinting_brochures.py --headless --url https://www.uprinting.com/brochure-printing.html --out uprinting_brochures_prices.csv

Notes
- Use --limit-per-attr 3 to test quickly before running all combinations.
- Output CSV columns: Size (before folding), Paper Type, Folding, Printed Side, Bundling, Tabbing, Quantity, Printing Time, Price.
"# webscrapping_price_aditya" 
