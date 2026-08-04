# Inventory Forecast API

Packages `predict_inventory.ipynb` into a deployable FastAPI service with two endpoints.

## Files

- `inventory_pipeline.py` — the model logic, extracted from the notebook (unchanged
  behavior, one bug fixed — see below)
- `main.py` — the FastAPI app (`/train`, `/predict`, `/health`)
- `requirements.txt` — dependencies
- `test_data.csv` / `make_test_data.py` — synthetic data used to verify the API works;
  safe to delete before deploying, or keep for future testing

## What changed vs. the notebook

- **Split into train / predict.** The notebook trained and forecasted in one script.
  Training (1500 CatBoost iterations) is comparatively slow to run on *every* upload,
  so it's now its own endpoint you call periodically (e.g. weekly, or whenever you
  want the model to learn from newer data). `/predict` reuses the last trained model
  and only needs to do the fast forecast + classify steps.
- **Bug fix in `forecast_future`:** the recursive forecast loop was calling
  `model.predict(future_data)` on a DataFrame that still contained columns the model
  wasn't trained on (`Sum of Qty`, `TOTSTK`, etc., alongside the lag/rolling features).
  CatBoost matches DataFrame columns to training features positionally, not by name,
  so this could silently misalign features rather than error. Fixed by explicitly
  selecting the trained feature columns before predicting.
- **Basic input validation** — `load_data` now checks for required columns and raises
  a clear error instead of failing deep inside pandas.

Both endpoints were tested end-to-end with synthetic data before delivery (see
`make_test_data.py`).

## Run locally

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

Then:

```bash
# 1. Train (do this once, and again whenever you want to refresh the model)
curl -X POST http://localhost:8000/train -F "file=@your_historical_data.csv"

# 2. Predict (call this on every upload / whenever you need fresh forecasts)
curl -X POST http://localhost:8000/predict -F "file=@your_historical_data.csv"
```

Both expect a CSV with columns:
`FiscalWk, Brand Name, SubCat Code, Colour Desc, Size Desc, Barcode C, Sum of Qty, TOTSTK`

`/predict` returns JSON matching your target sheet layout:
`id, product_code, product_category, current_stock, forecast_demand, forecast_period, inventory_status, purchase_quantity, ml_id`

## Deploy (Render — same steps work on Railway/Fly.io)

1. Push this folder to a GitHub repo.
2. On [render.com](https://render.com): New → Web Service → connect the repo.
3. Build command: `pip install -r requirements.txt`
4. Start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`
5. Deploy. You'll get a URL like `https://your-inventory-api.onrender.com`.

⚠️ **Model storage on Render's free tier is ephemeral** — `model.cbm` will be wiped on
every redeploy/restart, so you'll need to call `/train` again after each deploy. For
persistence, either:
- upgrade to a plan with a persistent disk, or
- save `model.cbm` to cloud storage (e.g. Google Drive, since you're already storing
  data there, or S3/GCS) after training, and load it from there on startup.

## Wiring into your current upload flow

Given your flow is *user uploads data → stored in Drive*, the natural integration point:

```js
async function handleUpload(csvFile) {
  // 1. Your existing step
  await uploadToDrive(csvFile);

  // 2. Get fresh forecasts
  const formData = new FormData();
  formData.append("file", csvFile);

  const response = await fetch("https://your-inventory-api.onrender.com/predict", {
    method: "POST",
    body: formData,
  });
  const forecasts = await response.json();
  displayForecasts(forecasts);
}
```

Trigger `/train` separately — e.g. a weekly cron job (GitHub Actions, or a scheduled
Cloud Function) that pulls the latest cumulative CSV from Drive and POSTs it to
`/train`, so predictions stay fast and the model still gets refreshed regularly.

Before going live: lock down CORS in `main.py` (`allow_origins`) to your actual website
domain instead of `"*"`, and consider adding an API key check if this endpoint is public.
