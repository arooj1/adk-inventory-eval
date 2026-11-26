# adk-inventory-eval

An inventory assistant built with Google's Agent Development Kit (ADK), and the golden dataset
used to evaluate it.

The point of the project: an agent can give the right answer for the wrong reason. If it guesses
a stock level without querying the database, the answer may look correct today and be wrong
tomorrow. A golden dataset that checks *which tools the agent called*, not only *what it said*,
catches that.

> Work in progress. Built for a LinkedIn series in December 2026.

## What's here (planned)
- `inventory_agent/` — the ADK agent and its read-only database tools
- `eval/` — the golden dataset (ADK evalset) and eval config
- `data/` — the dataset (download separately, see `data/README.md`)

## Data
Uses the *Simulated Inventory Management Database and Object-Centric Event Logs for Process
Analysis* by Alessandro Berti, published on Zenodo
([record 15515788](https://zenodo.org/records/15515788)) under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The data is synthetic.

## Requirements
- Python 3.10+
- A Google Cloud project with Vertex AI enabled, and `gcloud` signed in on your machine
- Note: running evalsets uses the paid Vertex Gen AI Evaluation Service. Set a budget alert.

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # then fill in your own project and region
```

## License
Code: MIT. Data: CC BY 4.0, by its author.
