# adk-inventory-eval — project context

Public demo repo by Arooj Qureshi (GitHub: arooj1). It shows why a golden dataset matters
for agent evaluation, using Google's Agent Development Kit (ADK) and Vertex AI Agent Engine.
It backs two LinkedIn posts.

## Purpose and deadlines
- **Dec 7, 2026 post:** golden datasets for agent evaluation. Screenshots of the ADK
  playground (`adk web`), sessions, evaluation results, and usage/token counts.
- **Dec 11, 2026 post:** part two. Prompt/context caching, process optimisation, memory
  management and tagging, shown as a before/after token-cost drop on the same agent.
- **Target:** working build and eval runs by about Dec 3, leaving time for carousel design
  (Sketch Bold design system).

## Decisions so far
- **Use case:** inventory assistant chatbot (text, not voice). Voice is a possible later post.
  It was dropped for now because voice is harder to evaluate and doesn't fit the timeline.
- **Data:** "Simulated Inventory Management Database and Object-Centric Event Logs for Process
  Analysis" by Alessandro Berti, Zenodo record 15515788, CC BY 4.0. Synthetic SAP-style tables:
  Materials, sales orders and items, purchase orders and items, purchase requisitions,
  goods receipts and issues, MaterialStocks, MaterialDocuments, SalesDocumentFlows,
  OrderSuggestions. Credit the author in README and data/README.md.
  - Rejected: Open Canada "Open Data Inventory" (a catalogue of government datasets, not stock;
    no longer maintained); Statista data-centre inventory (paywalled, masked values, no licence);
    UCI Online Retail II (no stock levels; licence unclear between UCI and the R package).
- **No employer data.** Nothing from Bell. Use Arooj's personal GCP project only. Check every
  screenshot for project IDs, billing account details and emails before posting.
- **Credentials:** Arooj authenticates `gcloud` herself on her own machine. Claude never handles
  credentials. `.env` is gitignored; only `.env.example` is committed.
- **Stack:** Python, `google-adk==2.15.1` (latest at setup, Nov 25 2026), Gemini on Vertex AI,
  SQLite read-only access to the dataset, deploy to Vertex AI Agent Engine.
- **Evaluation:** ADK evalsets. Score tool trajectory (did it call the right tools in the
  right order) and final response. The post's core point is the "lucky hallucination":
  a right answer without the database call still fails.
- **Golden dataset plan:** about 20–30 cases in three tiers — single lookups, multi-step
  questions, and trap questions (unknown material, ambiguous request, out-of-scope) where the
  right behaviour is to refuse or ask.
- **Cost:** evalset evaluation uses the paid Vertex Gen AI Evaluation Service. Set a budget
  alert on the GCP project before running evals.

## Planned tools (pending a look at the real schema)
stock lookup, below-reorder check, purchase order status, supplier lead time, reorder
suggestion. Finalise after inspecting `data/inventory_management.db`.

## Open items
- Download `inventory_management.db` from Zenodo into `data/` (the build sandbox can't reach
  Zenodo).
- Confirm GCP project and region with Arooj.
