# MuleTrace-IN v2 — Real-Time AML & Mule Account Detection

IIM Capstone Project. 500K+ synthetic UPI/IMPS transactions with IP, device,
and geolocation intelligence. Four-model ensemble: XGBoost + Isolation Forest +
GNN (Simple Graph Convolution) + Louvain community detection.

**Live demo:** deployed on Streamlit Community Cloud (see below).

## Dashboard pages
1. **Overview** — KPIs, daily volume, score distributions, activity heatmap
2. **Alert Queue** — ranked ensemble alerts with dismiss/escalate workflow
3. **Investigate** — per-account scorecard, ego network graph, session intel
4. **Geo Intelligence** — India mule-concentration map, hotspot districts
5. **Model Analytics** — held-out test metrics, PR curves, business impact

## Deploy on Streamlit Community Cloud (free)
1. Push this folder to a **public GitHub repo**
2. Go to https://share.streamlit.io → **Create app**
3. Sign in with GitHub → select the repo → branch `main` → file `streamlit_app.py`
4. Click **Deploy** — public HTTPS URL in ~3 minutes

## Run locally
```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```

## Regenerating data
Scores are precomputed (`data/*.parquet`). To regenerate from scratch, use
`aml_simulator_v2.py` and `train_models_v2.py` from the full project package.

## Note on data
All data is synthetic, generated from FATF mule-account typologies
(fan-in/fan-out, smurfing, round-tripping, dormant-activation, rapid
pass-through) with realistic hard negatives (SME pass-through, shared family
devices, travellers, VPN users). No real customer data is used.
