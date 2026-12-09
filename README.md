# AI Stock Screener (NSE)

Ask in plain English, for example "debt-free IT stocks with high ROE" or "top 5 pharma stocks by revenue growth", and get a filtered, sorted list of Indian stocks.

## How it works

1. **Parse.** Gemini (`gemini-2.5-flash`) turns the question into a structured filter: sectors, P/E range, minimum ROE, maximum debt/equity, growth, margin, market cap, dividend yield, sort field and limit.
2. **Fetch.** The backend pulls current fundamentals from yfinance for a fixed universe of about 110 NSE stocks across 11 sectors, in parallel with a thread pool.
3. **Filter and rank.** The filters run over that data, and the API returns the parsed filters together with the results, so you can see exactly how the question was read.

## Stack

- **Backend:** FastAPI, google-genai, yfinance (`backend/`), deployed on Render (`Procfile`)
- **Frontend:** React, Vite, Tailwind, shadcn/ui (`frontend/`)

## Run locally

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
echo "GEMINI_API_KEY=your-key" > .env
uvicorn backend.main:app --reload
```

```bash
cd frontend && npm install && npm run dev
```

`POST /api/screener/search` with `{"query": "undervalued banking stocks"}` returns `parsed_filters`, `count` and `results`.

## Limitations

- The universe is a hand-picked list of about 110 large and mid caps, not the whole exchange.
- Data comes from yfinance, which is unofficial and sometimes missing fields.
- This is a screener, not a prediction model. There is no backtest and no claim about returns.
