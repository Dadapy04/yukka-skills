---
name: kronos
description: Kronos foundation model for financial K-line (OHLCV) forecasting — probabilistic price/volume prediction, batch forecasting, backtesting, and fine-tuning on your own CSV data. Use when the user wants a forecast for a stock, crypto pair, or any OHLCV series, a backtest of a Kronos signal, or to fine-tune Kronos on custom candles. Source repo cloned at ~/workspace/research/Kronos.
---

# Kronos

Kronos is the first open-source foundation model for financial candlesticks (K-lines), pre-trained on data from 45+ global exchanges (paper: arXiv 2508.02739, AAAI 2026). It tokenizes OHLCV sequences and autoregressively forecasts future candles. It is a **forecasting model, not a trading bot**: it outputs predicted OHLCV, never places orders. Source repo: [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) (MIT), cloned at `~/workspace/research/Kronos`.

## Model zoo (Hugging Face `NeoQuasar/*`)

| Model | Tokenizer | Max context | Params |
|---|---|---|---|
| Kronos-mini | Kronos-Tokenizer-2k | 2048 | 4.1M |
| Kronos-small | Kronos-Tokenizer-base | 512 | 24.7M |
| Kronos-base | Kronos-Tokenizer-base | 512 | 102.3M |
| Kronos-large | Kronos-Tokenizer-base | 512 | 499.2M (not open-source) |

Default choice: **Kronos-small** (`NeoQuasar/Kronos-small` + `NeoQuasar/Kronos-Tokenizer-base`). Use mini when the lookback needs to exceed 512 bars; use base when accuracy matters more than speed. `max_context` for small/base is **512** — keep `lookback` ≤ 512 (the predictor truncates longer input automatically).

## When to use

- Forecast the next N candles of any OHLCV series (stocks, crypto e.g. BTC/USDT — the live demo forecasts BTC/USDT 24h — forex, indices). The model is market-agnostic; it only sees candles.
- Backtest a simple top-K strategy from Kronos signals (`examples/run_backtest_kronos.py`, `finetune/qlib_test.py`).
- Fine-tune Kronos on your own market/data (CSV path: `finetune_csv/`, Qlib path: `finetune/`).
- Explore predictions interactively via the web UI (`webui/`, Flask on port 7070).

## When NOT to use

- Never treat a forecast as financial advice or a trading signal on its own: predictions are probabilistic samples, no confidence calibration for live money, and the model has no knowledge of news, order flow, or events after its training data. Always say so.
- Do not use it for non-OHLCV data. Input must be candles.
- Do not use the repo's akshare examples for non-Chinese markets — they fetch Chinese A-share data. For crypto/US stocks, supply your own OHLCV CSV (see input format below).

## Setup

Working dir for all commands: `~/workspace/research/Kronos`. Python 3.10+. Torch is **not** installed on this machine (checked 2026-11-19); installing it is heavy, so do it only when the user actually wants a forecast, and say so first.

## Setup status (2026-11-19 — INSTALLED, smoke test PASSED)

- **Venv (per-skill, inside repo dir):** `~/workspace/research/Kronos/.venv` (Python 3.12.3, ~1.2 GB). Activate: `source ~/workspace/research/Kronos/.venv/bin/activate`. Never install into system python.
- **Installed:** `pip install -r requirements.txt` — torch **2.15.0+cpu** (CPU-only wheel from `https://download.pytorch.org/whl/cpu`, installed first so requirements' `torch>=2.0.0` doesn't pull the CUDA build), numpy 2.5.5, pandas 2.2.2, einops 0.8.1, huggingface_hub 0.33.1, matplotlib 3.9.3, tqdm 4.67.1, safetensors 0.6.2. `TMPDIR=~/tmp` was used (`/tmp` tmpfs is only 512 MB).
- **Weights (local, no Hub download needed at predict time):** `~/workspace/research/Kronos/pretrained/tokenizer-base/` (config.json + model.safetensors, 15,842,368 B) and `~/workspace/research/Kronos/pretrained/small/` (config.json + model.safetensors, 98,980,656 B) — pinned revisions from `tests/test_kronos_regression.py` (tokenizer `0e0117387f…`, small `901c26c1…`).
- **Network quirk (this machine):** the egress proxy is slow to first byte — `huggingface_hub`'s default 10 s timeout fails (`LocalEntryNotFoundError` on config, `ProxyError` on the XET token endpoint for weights). Fix: `HF_HUB_ETAG_TIMEOUT=120 HF_HUB_DOWNLOAD_TIMEOUT=120`. Plain `curl -sSL` to huggingface.co works; that's how the weights above were fetched.
- **Verification that passed (2026-11-19):**
  ```bash
  cd ~/workspace/research/Kronos
  .venv/bin/python -m py_compile model/kronos.py model/module.py examples/prediction_example.py  # COMPILE-OK
  .venv/bin/python -c "import torch; print(torch.__version__, torch.cuda.is_available())"          # 2.15.0+cpu, cuda False
  TMPDIR=~/tmp OMP_NUM_THREADS=4 .venv/bin/python smoke_test.py                                     # SMOKE TEST OK, exit 0
  ```
  `smoke_test.py` (in repo dir) loads Kronos-small + base tokenizer from `./pretrained/`, CPU, lookback 128, pred_len 8, `top_k=1, top_p=1.0`, on `tests/data/regression_input.csv` — outputs 8 forecast candles (open/high/low/close/volume/amount), e.g. close 11.063 → 11.081. No live trading, no orders, no live data feed — input is the repo's bundled CSV.
- **Still missing / not set up:** Web UI deps NOT installed (`webui/requirements.txt`: flask, plotly) — install only if the UI on :7070 is wanted. Kronos-mini/base weights NOT downloaded (only small). Fine-tune path NOT set up (no `pyqlib`, no Qlib data; CPU training would be very slow anyway). First `from_pretrained("NeoQuasar/...")` Hub load still needs the `HF_HUB_*_TIMEOUT=120` env vars above; prefer the local `./pretrained/` paths.
- **No key needed:** model is local; no LLM/API key is used anywhere in this skill.

```bash
cd ~/workspace/research/Kronos
pip install -r requirements.txt   # numpy, pandas, torch>=2.0, einops, huggingface_hub, matplotlib, tqdm, safetensors
```

- No API key needed: pre-trained weights download from the public Hugging Face Hub on first use (`Kronos.from_pretrained("NeoQuasar/Kronos-small")`). First download is ~100 MB (small) / ~400 MB (base); needs internet.
- GPU optional: predictor auto-detects CUDA, otherwise runs on CPU (slow but works; regression tests are CPU-pinned).
- Web UI extra deps: `pip install -r webui/requirements.txt` (flask, flask-cors, plotly).
- Fine-tune via Qlib only: `pip install pyqlib` + local Qlib data (see `finetune/config.py`).

## Usage: forecast (the core workflow)

```python
import pandas as pd
from model import Kronos, KronosTokenizer, KronosPredictor

tokenizer = KronosTokenizer.from_pretrained("NeoQuasar/Kronos-Tokenizer-base")
model = Kronos.from_pretrained("NeoQuasar/Kronos-small")
predictor = KronosPredictor(model, tokenizer, device="cpu", max_context=512)

df = pd.read_csv("./data/YOUR_OHLCV.csv")          # columns: timestamps, open, high, low, close, volume, amount
df["timestamps"] = pd.to_datetime(df["timestamps"])
lookback, pred_len = 400, 120
x_df = df.loc[:lookback-1, ["open", "high", "low", "close", "volume", "amount"]]
x_timestamp = df.loc[:lookback-1, "timestamps"]
y_timestamp = df.loc[lookback:lookback+pred_len-1, "timestamps"]

pred_df = predictor.predict(
    df=x_df, x_timestamp=x_timestamp, y_timestamp=y_timestamp,
    pred_len=pred_len, T=1.0, top_p=0.9, sample_count=1,
)
print(pred_df.head())   # forecasted open/high/low/close/volume/amount, indexed by y_timestamp
```

### Input format

- DataFrame with columns `open, high, low, close` (required); `volume`, `amount` optional (filled with 0 if missing). `timestamps` as a separate datetime Series for history (`x_timestamp`) and for the future periods (`y_timestamp`).
- `lookback` ≤ `max_context` (512 for small/base, 2048 for mini). `pred_len` = how many future candles to forecast.
- Sampling knobs: `T` (temperature, default 1.0), `top_p` (nucleus sampling, default 0.9), `sample_count` (number of forecast paths averaged; raise for smoother, more stable forecasts).

### Batch forecasting (multiple assets at once)

```python
pred_df_list = predictor.predict_batch(
    df_list=[df1, df2, df3],
    x_timestamp_list=[x_ts1, x_ts2, x_ts3],
    y_timestamp_list=[y_ts1, y_ts2, y_ts3],
    pred_len=pred_len, T=1.0, top_p=0.9, sample_count=1, verbose=True,
)
```

All series must share the same lookback length and the same `pred_len`.

### Runnable examples (in `examples/`)

- `python examples/prediction_example.py` — full forecast + plot vs ground truth (expects `./data/XSHG_5min_600977.csv`; adapt the CSV path for your own data).
- `python examples/prediction_wo_vol_example.py` — forecast without volume/amount.
- `python examples/prediction_batch_example.py` — batch prediction.
- `python examples/run_backtest_kronos.py` — backtest script.
- `python examples/prediction_new.py`, `prediction_cn_markets_day.py`, `prediction_akshare_2024-2025.py` — Chinese A-share variants via akshare (CN markets only).

## Web UI

```bash
cd ~/workspace/research/Kronos/webui
bash start.sh        # or: python3 run.py ; serves http://localhost:7070
```

If the model library is unavailable it falls back to simulated predictions — say so if that happens; simulated output is not a real forecast.

## Fine-tuning on your own data

Two paths; the CSV path is the simpler one and works for any market (crypto included):

**CSV path (`finetune_csv/`, see its `README.md`):** CSV must have `timestamps, open, high, low, close, volume, amount` (volume/amount may be 0). Edit `finetune_csv/configs/config_ali09988_candle-5min.yaml` (data path, `lookback_window`, `predict_window`, `max_context`), then run the training scripts in `finetune_csv/` (`finetune_tokenizer.py`, `finetune_base_model.py`, or `train_sequential.py` for tokenizer-then-predictor). Example data: `finetune_csv/data/HK_ali_09988_kline_5min_all.csv`.

**Qlib path (`finetune/`, Chinese A-share demo):** edit paths/hyperparameters in `finetune/config.py` (`qlib_data_path`, `dataset_path`, `save_path`, pretrained paths; set `use_comet = False` unless using Comet.ml), then:

```bash
python finetune/qlib_data_preprocess.py
torchrun --standalone --nproc_per_node=<NUM_GPUS> finetune/train_tokenizer.py
torchrun --standalone --nproc_per_node=<NUM_GPUS> finetune/train_predictor.py
python finetune/qlib_test.py --device cuda:0   # backtest, top-K strategy vs benchmark
```

## Tests / verification

```bash
cd ~/workspace/research/Kronos
python3 -m py_compile model/kronos.py model/module.py examples/prediction_example.py   # syntax check, no torch needed
python -m pytest tests/test_kronos_regression.py   # NEEDS torch + HF model download (pinned revisions); CPU ok
```

Verification done 2026-11-19: `py_compile` passes on model + examples; **smoke test PASSED** — Kronos-small loads from local weights and forecasts 8 candles from `tests/data/regression_input.csv` (see "Setup status" above; script `smoke_test.py` in repo dir). Status is **installed and working on CPU**. Never claim a forecast was run until dependencies are installed and the model loads.

## Limitations

- Probabilistic: same input can give different outputs across samples; average over `sample_count` > 1 for stability, and never present a single sampled path as "the" prediction.
- No live data feed in the repo — you must supply OHLCV (exchange export, yfinance, CCXT, etc.). Kronos never fetches market data itself (except the akshare CN examples).
- Raw signals only: the demo backtest is a simple top-K strategy with no transaction costs, slippage, portfolio optimisation, or risk-factor neutralisation — do not present backtest returns as achievable live returns.
- Kronos-large weights are not open-source; small/base/mini are.
- Fine-tuning needs GPU for practical runtimes; CPU training is possible but very slow.
