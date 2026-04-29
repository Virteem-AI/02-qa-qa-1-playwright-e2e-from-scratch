# Installation - QA-1

## Prerequisites

- Python 3.11+.
- `pip`.
- GitHub Copilot Chat or Agent Mode.
- Chromium installed through Playwright.

## Setup

From the `repo/` folder:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
playwright install chromium
```

Start the application:

```bash
python app.py
```

Open `http://localhost:5000` in a browser.

## Verification

After creating the tests, run:

```bash
pytest tests/test_e2e.py -v
```
