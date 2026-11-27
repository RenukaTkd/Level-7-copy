# Setup guide

This guide takes you from a fresh clone to a working forecast, then optionally to your own deployed API and UI.

| Goal | Sections | Time |
|---|---|---|
| Run the model and tests locally | 1–4 | ~10 min |
| Use the manager UI locally | 1–5 | ~15 min |
| Add LLM briefings | 6 | ~5 min |
| Deploy your own copy (Vercel + Streamlit Cloud) | 7–9 | ~30 min |

---

## 1. Prerequisites

| Tool | Version | Notes |
|---|---|---|
| Python | 3.12 (3.11+ works) | 3.12 matches Vercel and CI; pinned in `.python-version` |
| Git | any recent | |
| OpenMP (macOS only) | — | XGBoost needs it: `brew install libomp` |
| VS Code (optional) | — | With the Python extension |

Check your Python version:

```bash
python3.12 --version
```

No API keys are needed for steps 1–5. LLM keys are optional (section 6).

---

## 2. Get the code

```bash
git clone https://github.com/RenukaTkd/Level-7-restaurant-project.git
cd Level-7-restaurant-project
```

---

## 3. Create the environment

macOS / Linux:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
```

Windows (PowerShell):

```powershell
py -3.12 -m venv .venv
.venv\Scripts\activate
pip install -r requirements-dev.txt
```

`requirements-dev.txt` installs the API runtime (`requirements.txt`) plus Streamlit, uvicorn and pytest.

In VS Code, run **Python: Select Interpreter** and choose `.venv`.

Create your local settings file:

```bash
cp .env.example .env        # Windows: copy .env.example .env
```

`.env` is git-ignored. Never commit it.

---

## 4. Train and test

```bash
python scripts/train.py     # data → backtest → baselines → model → reports (~10 s)
pytest -q                   # expect: 18 passed
```

`train.py` regenerates everything in `data/`, `models/` and `reports/`. Because the seed is fixed (`SEED = 42`), the
results match the committed ones. Check with:

```bash
git status                  # metric files should be unchanged
```

On a different OS or XGBoost build, model files may differ by tiny floating-point amounts; the metrics stay the
same to 2 decimal places.

---

## 5. Run the API and UI locally

Start the API (terminal 1):

```bash
uvicorn api.index:app --reload --port 8000
```

- Swagger docs: http://127.0.0.1:8000/docs
- Health check: http://127.0.0.1:8000/health

Start the UI (terminal 2):

```bash
streamlit run app/streamlit_app.py
```

The UI has two modes, chosen by `API_URL` in `.env`:

| `API_URL` | Mode | What happens |
|---|---|---|
| blank (default) | Local | The UI loads the model directly; no API needed |
| `http://127.0.0.1:8000` | API | The UI calls your running API |

The sidebar shows which mode is active.

### Makefile shortcuts

| Command | Does |
|---|---|
| `make install` | Install dev requirements |
| `make train` | Run `scripts/train.py` |
| `make test` | Run the tests |
| `make api` | Start the API on port 8000 |
| `make ui` | Start the Streamlit UI |
| `make llm` | Run the LLM comparison |
| `make all` | Train, test, then compare LLMs |

---

## 6. Add LLM briefings (optional)

Fill in the keys you have in `.env`. A blank key means that provider is reported as **skipped**; the forecast and the
no-AI template briefing still work.

| Variable | Provider | Default model (override variable) |
|---|---|---|
| `ANTHROPIC_API_KEY` | Claude | `claude-opus-5-5` (`CLAUDE_MODEL`) |
| `OPENAI_API_KEY` | OpenAI GPT | `gpt-5-mini` (`OPENAI_MODEL`) |
| `GEMINI_API_KEY` (or `GOOGLE_API_KEY`) | Google Gemini | `gemini-2.5-flash` (`GEMINI_MODEL`) |

Run the comparison across four what-if scenarios:

```bash
python scripts/compare_llms.py   # writes reports/llm_summary.csv and reports/llm_outputs.md
```

Or ask the local API for one briefing:

```bash
curl -s -X POST http://127.0.0.1:8000/explain \
     -H 'content-type: application/json' -d '{"provider":"claude"}'
```

Only aggregated numbers are sent to providers; no personal data is involved.

---

## 7. Deploy the API to Vercel

1. Push the repo to your own GitHub account.
2. On vercel.com: **Add New → Project**, import the repo.
3. Framework preset: **Other**. Leave build settings at their defaults; `vercel.json` already configures the function.
4. Under **Environment Variables**, add the LLM keys you want and, optionally, `API_KEY` (see below).
5. Deploy, then check `https://<project>.vercel.app/health` and `/docs`.
6. If requests redirect to a Vercel login page, turn off **Deployment Protection** in the project settings (or keep it
   on and use `API_KEY` instead).

CLI alternative: `npm i -g vercel && vercel --prod`.

**Optional API key.** If `API_KEY` is set on Vercel, every route except `/`, `/health` and `/docs` requires the header
`x-api-key: <value>`. Set the same value in the Streamlit secrets (section 8).

Notes:

- Linux installs `xgboost-cpu` to stay inside Vercel's function size limit (handled in `requirements.txt`).
- `.vercelignore` keeps the UI, tests and docs out of the function bundle.
- To roll back: **Vercel → Deployments → Promote** the previous deployment.

---

## 8. Deploy the UI to Streamlit Community Cloud

1. On share.streamlit.io: **New app**, pick your repo and branch.
2. Main file path: `app/streamlit_app.py`.
3. Advanced settings → Python version: **3.12**.
4. **Secrets** (template in `.streamlit/secrets.toml.example`):

   ```toml
   API_URL = "https://<project>.vercel.app"
   API_KEY = ""          # only if you set one on Vercel
   ```

5. Deploy. The sidebar should read **Connection: API · https://<project>.vercel.app**.

Streamlit Cloud installs `app/requirements.txt` (version ranges, so wheels exist for its Python version), not the
root `requirements.txt`.

---

## 9. CI and retraining

GitHub Actions (`.github/workflows/ci.yml`) runs on every push and pull request:

1. Installs `requirements-dev.txt` on Python 3.12
2. Retrains the model and compares its hash with the committed one (a mismatch is a warning, not a failure)
3. Runs the tests

To retrain after new data:

```bash
python scripts/train.py && pytest -q
git add data models reports && git commit -m "Retrain model"
git push                     # CI checks it; Vercel redeploys automatically
```

### Using real data

Replace `data/sales_history.csv` with a POS export that has one row per day and these columns:

| Column | Required | Meaning |
|---|---|---|
| `date` | yes | Trading day, no gaps (record closed days with `closed = 1`) |
| `covers` | yes | Guests served |
| `revenue` | yes | Net sales in £ |
| `promo`, `temp_c`, `rain`, `closed` | no | Promotion flag, max temperature, rain flag, closed flag |

Then re-run `scripts/train.py`. Loading stops with a clear message if dates are missing or values are negative. Keep
real data out of a public repository.

Staffing ratios, cost assumptions and model settings all live in `src/forecast/config.py`.

---

## 10. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `XGBoostError: ... libomp.dylib` on macOS | OpenMP missing | `brew install libomp` |
| `No module named 'xgboost'` on Streamlit Cloud | Install failed for that Python version | Set Python 3.12 in app settings; keep `app/requirements.txt` ranges |
| `No module named 'api'` from uvicorn | Started outside the repo root | `cd` to the repo root, activate `.venv`, rerun |
| Every Vercel route returns 404 | Rewrite not applied | Keep `vercel.json` unchanged; the 404 body shows the path the app received |
| Vercel returns 302 to a login page | Deployment Protection is on | Disable it, or protect with `API_KEY` |
| API returns 401 `invalid or missing x-api-key` | `API_KEY` set on Vercel | Send the header, or add `API_KEY` to Streamlit secrets |
| Briefing shows provider **skipped** | No key for that provider | Add the key to `.env` (local) or platform secrets |
| `/explain` returns 502 | Provider API error | Check the key and model name; the response gives the reason |
| CI warns "model hash differs" | Different platform or XGBoost build | Expected across OSes; metrics are unaffected |
| Port 8000 or 8501 in use | Another process | `uvicorn ... --port 8001` / `streamlit run ... --server.port 8502` |
