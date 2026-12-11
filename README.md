# GA4 Product Funnel Analysis

This product analytics case study uses Google's public GA4 ecommerce sample to explore where shopping sessions leave the purchase journey. It turns the findings into an interactive dashboard and testable recommendations.

## Findings

The analysis covers **November 26, 2020 through January 31, 2021**. In that window, 20.3% of sessions viewed a product and 0.98% ended in a purchase. Discovery is the largest funnel loss; among sessions that added a product to cart, 65% did not begin checkout. The report also compares channels, devices, countries, listing pages, price bands, and new-user retention.

The project queries Google's public, obfuscated BigQuery sample directly; no CSV dataset is included. These results illustrate the analysis method and should not be treated as benchmarks for another store.

## Project contents

- `dashboard.html` — standalone interactive report; open it directly in a browser.
- `ga4_funnel_analysis.ipynb` — notebook with the analysis and SQL, organized by question.
- `generate_dashboard.py` — queries BigQuery, computes results, and rebuilds the dashboard.
- `queries.py`, `metrics.py`, `stats_utils.py`, `charts.py` — shared query, calculation, and chart logic.
- `templates/` — dashboard layout, styles, and reusable sections.
- `product_brief_ga4_funnel.md` and `product_brief_context.json` — reviewed report narrative and its source metrics, embedded in the dashboard.
- `powerbi_export.py` — optional export of analysis tables for a Power BI model.
- `tests/` — offline tests for query builders, calculations, templates, and configuration.
- `docs/DASHBOARD_GUIDE.md` — setup, regeneration, validation, and publishing instructions.

## Deploy on Vercel

This is a static site: import the repository into Vercel with the **Other** preset,
no build command, and `.` as the output directory. The root `index.html` redirects
to the interactive `dashboard.html`; no server or deployment secrets are needed.
See the [dashboard guide](docs/DASHBOARD_GUIDE.md) for regeneration and publishing.

## Run the analysis

Use Python 3.11 or later and install the dependencies:

```bash
pip install -r requirements.txt
```

The analysis queries Google's public BigQuery dataset, but BigQuery jobs are billed to your Google Cloud project. Authenticate with Application Default Credentials, then set the project:

```bash
gcloud auth application-default login
```

```powershell
$env:GA4_PROJECT_ID = "your-gcp-project-id"
python generate_dashboard.py --dry-run
python generate_dashboard.py
```

The dry run estimates query size without executing the analysis. Each query has a default 5 GB billed-bytes cap. Set `GA4_DATASET`, `GA4_DATE_START`, and `GA4_DATE_END` to analyze another GA4 BigQuery export; see [config.py](config.py) and the [dashboard guide](docs/DASHBOARD_GUIDE.md) for options.

To explore the notebook, install Jupyter and open `ga4_funnel_analysis.ipynb`. Generating a new AI-written brief is optional and requires an API key; the committed reviewed brief is used by default.

## Checks

The test suite runs without BigQuery credentials or network access:

```bash
pip install -r requirements.txt -r requirements-dev.txt
python -m pytest -q
```

GitHub Actions runs linting and these tests on pushes and pull requests. A separate workflow can regenerate the dashboard weekly when its Google Cloud keyless-authentication settings are configured.

## Notes on the data

- The sample is obfuscated and historical; validate patterns on production data before acting on them.
- Add-to-cart tracking is absent on many sample days before November 26, 2020, so those days are excluded.
- Session traffic source, user identity, and item-list fields have limitations documented in the dashboard's data-quality section.
- Revenue estimates use item prices and are not profit estimates.

## License

MIT. See [LICENSE](LICENSE).
