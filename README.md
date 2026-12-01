# WattWise

**A carbon- and cost-aware UK home-energy optimisation platform.**

WattWise pulls two live UK signals for your region — the **electricity price** (p/kWh, Octopus
Agile) and the **grid carbon intensity** (gCO₂/kWh, NESO) — forecasts them, and works out *when*
to run flexible appliances (EV charging, heat pump, dishwasher, washing machine) so they finish by
your deadline while being as cheap and as clean as possible. It then shows the **£ and kg CO₂ saved**
versus running at the 4–7 pm peak.

Final-year BSc (Hons) Computer Science project — Nancy Peter, UA92 Manchester.

---

## What it does (the full loop, working on real data)

**Live price + carbon data → forecast → optimise appliance times → measure the £ and CO₂ saved.**

Built and running end to end:

- ✅ **Data pipeline** — pulls real half-hourly price (Octopus) and carbon (NESO) data, cleans and combines it.
- ✅ **Exploratory analysis** — notebook comparing cost vs carbon across the day and by region.
- ✅ **Forecasting** — ML models (Linear / Random Forest / Gradient Boosting) benchmarked against a naive baseline, using a chronological train/test split.
- ✅ **Optimisation engine** — a constraint-based scheduler that places each appliance in its best slots while meeting deadlines, with a cheapest ↔ greenest control. Covered by unit tests.
- ✅ **Savings** — £ and kg CO₂ saved versus the evening peak.
- ✅ **App** — an interactive Streamlit interface that ties it together.

Planned extensions: an LLM assistant that explains the plan in plain English, a grid-scale
multi-agent simulation (what happens if thousands of homes shift to the same cheap hours), and a
published Power BI analytics dashboard.

> **Honesty note.** The price and carbon data are **real**. The appliance specifications are
> **illustrative** defaults you can edit, so the headline savings are real *for those inputs* rather
> than measured from a physical home. Nothing here claims proven real-world savings.

---

## Tech stack

Python · pandas · scikit-learn · a custom optimisation engine · Streamlit · Jupyter · pytest · Git.
Power BI is used for the separate analytics dashboard.

---

## Quick start (Windows / PowerShell)

```powershell
# 1. Create and activate a virtual environment
python -m venv .venv
.venv\Scripts\Activate.ps1

# 2. Install dependencies
pip install -r requirements.txt

# 3. Pull real data (free, no API key needed)
python backend/ingestion/carbon.py          # NESO carbon intensity
python backend/ingestion/octopus.py          # Octopus Agile prices
python backend/ingestion/fetch_history.py    # ~30 days of history for forecasting

# 4. Run the app
streamlit run app/app.py
```

On macOS / Linux, activate with `source .venv/bin/activate` instead.

Run the tests with `python -m pytest backend/tests/ -q`.

---

## Project structure

```
wattwise/
  app/
    app.py              # Streamlit interface
  backend/
    ingestion/          # pull real data from external APIs
      carbon.py           # NESO Carbon Intensity API
      octopus.py          # Octopus Agile prices
      fetch_history.py    # ~30 days of history for forecasting
      prepare_data.py     # clean + combine price and carbon
    optimisation/
      scheduler.py        # appliance scheduling engine
    tests/                # pytest unit tests
    data/                 # raw + processed datasets (git-ignored)
  notebooks/
    01_energy_exploration.ipynb
    02_forecasting.ipynb
    03_optimiser.ipynb
  requirements.txt
```

## Data sources

- **NESO Carbon Intensity API** — https://carbon-intensity.github.io/api-definitions/ (free, no key)
- **Octopus Energy API** — https://developer.octopus.energy/ (free public tariff data)

## Principles kept throughout

- Never present simulated or illustrative figures as real measured savings.
- Keep real data, published forecasts and model predictions clearly distinguished (a `data_type` column).
- The optimiser does the maths; any explanation layer only describes the results, it never invents them.
