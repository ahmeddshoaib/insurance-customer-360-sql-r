# Insurance Customer 360 with SQL and R

This project joins customer records with motor, health and travel policy tables while preserving customers who do not own every product. The resulting customer-level table supports product-ownership, cross-sell and communication-channel analysis.

The analysis covers **4,085 customer records** across four linked source tables. SQL creates a single customer-level view, while R turns ownership and communication patterns into commercial summaries and visuals.

## Business problem

Product teams often see separate policy systems rather than one customer relationship. A customer can hold motor, health, travel or several products, and a careless inner join can silently remove people who do not own every product. This project creates a dependable customer-level view before any cross-sell or channel recommendation is made.

The analytical value comes from retaining customers who do not own every product. Null policy references represent non-ownership in the demonstration data. A non-null reference with no matching policy would instead be a data-quality problem; the current implementation does not explicitly test for these orphan references.

## What I built

I integrated four tables through MotorID, HealthID and TravelID relationships, preserved the customer-level grain, created product-ownership and policy-count features, and wrote SQL queries for product and communication analysis. The public runner checks primary-key uniqueness and selected control totals; the tests check output grain and ownership reconciliation. Policy-ID relationships are used in LEFT JOINs, but the public DuckDB tables do not declare enforced FOREIGN KEY constraints or implement explicit orphan-reference checks.

## Decision outcome

The customer 360 supports three commercial questions:

1. Which customers hold motor, health and travel products?
2. Where are the strongest multi-policy and cross-sell opportunities?
3. Which contact channels fit different age, location and household segments?

The synthetic output contains **975 triple-policy customers**, a control total set by the data generator, and illustrative communication patterns by age and location. These demonstrate the workflow rather than establish findings about real insurance customers.

![Synthetic customer 360 overview](figures/customer_360_overview.png)

## Data model

```text
customers (one row per customer)
   |-- MotorID  --> motor_policies
   |-- HealthID --> health_policies
   `-- TravelID --> travel_policies
            |
            v
     LEFT JOIN customer_360
```

`LEFT JOIN` is deliberate: a missing product row can mean that a customer does not own that product. It is structural missingness, not automatically a data-quality failure.

## Technical controls

- Primary-key uniqueness checks for every table.
- Policy-ID joins linking customers to product tables; explicit orphan-reference validation is not implemented.
- One-row-per-customer assertion after joining.
- Consistent channel, location and gender categories supplied by the synthetic generator; no separate standardisation step is claimed.
- Explicit ownership flags and policy-count derivation.
- Output provenance recorded alongside the analytical tables.
- SQL logic separated from the R reporting layer.

## Commercial outputs

| Output | Use |
|---|---|
| Product ownership summary | Portfolio penetration and cross-sell baseline |
| Policy-count distribution | Identify single-, dual- and triple-policy cohorts |
| Channel by age/location | Target contact strategy |
| Family-household ownership | Bundle and advice-led outreach |
| Key and reconciliation checks | Check uniqueness and selected output totals; not a comprehensive data-quality audit |

The outputs support campaign design rather than automatic targeting. A single-policy customer may be a cross-sell candidate, but suitability, consent, eligibility and actual response evidence must still be applied before contact. The Customer 360 establishes a trustworthy analytical base for those later decisions.

![Synthetic channel mix](figures/channel_by_age.png)

## Repository guide

| Path | Purpose |
|---|---|
| `sql/01_build_customer_360.sql` | Relational integration and feature creation |
| `sql/02_commercial_insights.sql` | Reusable commercial queries |
| `scripts/generate_demo_data.py` | Synthetic four-table source system |
| `scripts/run_sql.py` | DuckDB execution and validation exports |
| `R/customer_insights.R` | R visualisation and management summaries |
| `tests/` | Row-grain, ownership and output checks |

## Run locally

Use Python 3.11 or later.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python scripts/run_sql.py
python -m unittest discover -s tests -v
Rscript R/customer_insights.R
```

The Python workflow uses the synthetic source tables in the repository. The R step reads the exported tables and requires readr, dplyr, tidyr, ggplot2 and scales. Passing the published checks does not establish comprehensive referential integrity.

## Data note

The included customer and policy records are demonstration data. The repository keeps the complete table structure, integration logic, validation controls and analytical outputs visible while excluding personal customer records.

## Limitations

- The demo preserves structure and selected aggregate counts, not real customer behaviour.
- Product ownership does not prove propensity or campaign response.
- Communication preference should be validated against consent and engagement data before use.
- Spark was evaluated conceptually in the academic report but is unnecessary at this public demo scale.

## Author

**Muhammad Ahmed Shoaib**<br>
SQL, customer analytics, data quality and decision support.
