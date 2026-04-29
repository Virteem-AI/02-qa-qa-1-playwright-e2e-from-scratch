# Starter repo - QA-1

TaskFlow mini-application to test with Playwright for Python.

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
playwright install chromium
python app.py
```

Then open `http://localhost:5000`.

## To Create During the Exercise

- `tests/test_e2e.py`

## Verification Command

```bash
pytest tests/test_e2e.py -v
```
