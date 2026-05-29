# 🌊 ARGO Ocean Intelligence — Django Dashboard

A full-stack Django web application for exploring Argo float oceanographic data,
featuring 10 ML/analytics algorithms and an AI-powered RAG chat interface.

## Quick Start

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Copy and fill in your credentials
cp .env.example .env

# 3. Run migrations (no DB models needed — uses your existing PostgreSQL)
python manage.py migrate --run-syncdb

# 4. Start the server
python manage.py runserver
```

Then open http://localhost:8000

## Features

| Algorithm | Description |
|-----------|-------------|
| 01 Trajectory Prediction | Linear regression on lat/lon over time |
| 02 T-S Diagram | Temperature vs Pressure scatter by cycle |
| 03 Temperature Profile | Linear fit across depth |
| 04 K-Means Clustering | Geographic cluster analysis |
| 05 PCA Projection | Dimensionality reduction of positions |
| 06 Density Heatmap | Observation density map |
| 07 kNN Nearest Neighbors | Find closest floats to a query point |
| 08 Float Summary Table | Aggregated stats per cycle |
| 09 Temperature Statistics | Distribution with histogram |
| 10 Top Profile Charts | Temperature profiles for first 3 cycles |

## AI Chat
Uses ChromaDB + Groq LLaMA-3.3-70B for RAG-powered answers.
Falls back to demo responses if GROQ_API_KEY is not set.

## Demo Mode
The dashboard works without a database connection — it generates
synthetic Argo-like data so you can see all features immediately.

## Project Structure
```
argo_site/
├── argo_site/          # Django project config
│   ├── settings.py
│   └── urls.py
├── dashboard/          # Main app
│   ├── views.py        # All API + page views
│   └── urls.py
├── templates/
│   └── dashboard/
│       └── index.html  # Single-page dashboard
├── requirements.txt
└── .env.example
```
