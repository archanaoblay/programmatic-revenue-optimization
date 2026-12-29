# Programmatic Revenue Optimization

A Python and Streamlit analytics project for understanding what drives publisher ad revenue and where further investigation may be useful. It uses a synthetic dataset, not confidential publisher or advertiser information.

[Open the Streamlit dashboard](https://programmatic-revenue-optimization.streamlit.app/)

## What it shows

- Filter ad-delivery records by app, geography, device, format and demand partner.
- Compare revenue, eCPM, response rate, win rate and click-through rate.
- Review date-level revenue and demand-partner revenue, eCPM and latency.
- Flag high-request, low-revenue inventory and unusual revenue observations.
- Generate rules-based suggestions for investigating unusually low or high partner eCPM.

The dashboard reports response/request as its "Fill Rate" metric. For an impression-based fill definition, calculate impressions/request instead. All percentage and monetary results describe the simulated dataset only.

## Run locally

Use Python 3.10+ and run the following from the repository root.

```bash
python -m pip install -r requirements.txt
python -m streamlit run dashboard/app.py
```

The bundled `ad_delivery_data.csv` is sufficient to run the dashboard. The generator in `src/generate_data.py` creates a separate `data/ad_delivery_data.csv` file containing 50,000 synthetic records with random seed 42 and injected scenarios to demonstrate diagnostics.

## Methodology

| Diagnostic | Method |
| --- | --- |
| eCPM | Revenue / impressions × 1,000 |
| Response rate | Responses / requests |
| Win rate | Wins / responses |
| CTR | Clicks / impressions |
| Revenue per request | Revenue / requests |
| Potential leakage | Requests at or above the 75th percentile and revenue at or below the 25th percentile |
| Revenue anomalies | Daily revenue outside mean ± 2 standard deviations |
| Partner recommendation | eCPM more than 20% above or below the average partner eCPM |

These simple rules flag candidates for investigation rather than establish causal effects. In production, compare matched formats and GEOs, account for traffic composition and seasonality, and validate changes through controlled experiments. The project does not perform forecasting, manage live ad inventory, or make automatic changes to a publisher's monetization setup.

## Repository structure

```text
dashboard/app.py          Streamlit dashboard
src/generate_data.py      Synthetic data generator
src/kpi_engine.py         Aggregate KPI calculation
src/demand_analysis.py    Demand partner diagnostics
src/anomaly_detection.py  Unusual revenue-day detection
src/revenue_leakage.py    Heuristic leakage flags
src/revenue_optimizer.py  Partner recommendation rules
ad_delivery_data.csv      Bundled simulated ad-delivery data
requirements.txt          Python dependencies
```

Built with Python, Pandas, NumPy and Streamlit.
