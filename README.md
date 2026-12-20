# Corporate Treasury Dashboard

**Skills:** Python (pandas, Plotly) · Streamlit · cash positioning · liquidity runway · revolver monitoring · investment ladders

**Keywords:** Treasury management · Cash management · Liquidity forecasting · Short-term investments · KPI dashboards

**[Live app](https://corporate-treasury-command-dashboard-4fyjkhjl4wwgzkdrezfydx.streamlit.app)**

I built a one-screen view of what a corporate treasury team checks every day: cash by bank and currency, how long the cash lasts, how much of the revolver is used, and when short-term investments mature.

![Liquidity runway](assets/liquidity_runway.svg)

**What I found** (sample data)
- **Operating cash burns about $1.3–1.4M a month,** taking ending cash from $12.0M in January to $5.3M in June
- **The $18M of undrawn revolver keeps total liquidity above $23M** through the forecast
- **The revolver is 40% used** ($12M drawn of $30M)

![Investment ladder](assets/investment_ladder.svg)

**Pages:** cash position, liquidity runway, revolver status, investment ladder (money market funds, T-bills, commercial paper) and risk indicators.

**Run it:**
```bash
pip install -r requirements.txt
streamlit run app.py
```

## Pipeline

```mermaid
flowchart LR
    S0["Bank balances<br/>by entity and currency"]
    S1["Runway forecast"]
    S2["Revolver status"]
    S3["Investment ladder"]
    S4["Risk flags and<br/>Streamlit pages"]
    S0 --> S1 --> S2 --> S3 --> S4
```
