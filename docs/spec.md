# SECOM yield platform: spec

## Users and questions
- User: test engineer (SECOM label = line test result). - User: test engineer (SECOM label = line test result).
  Why they care: they own yield monitoring; fails cost money and output,
  and a weekly yield view finds leads without manual digging.
- Q1: How does WEEKLY yield change over the period, and which weeks drop below normal?
- Q2: Which sensors differ most between passing and failing runs? (a lead to investigate, not a cause)
- Q3: Which sensors can we trust? Flag sensors missing in more than 20% of runs.Weaker comparisons of pass and fail. If sensor missing in 20% then there are only abt 80 comparisons made

## Grain
- One row = one production run (wafer or lot unknown).
- secom.data: one line per run, ~590 sensor values (UCI page says 591; TODO: verify by counting).
- secom_labels.data: one line per run, pass/fail label + timestamp.
- No ID column: files link ONLY by line position (line N <-> line N).
- Fragile: sorting/filtering either file breaks the link -> loader creates run_id from line number first.

## Yield definition
- Yield = runs passing (label -1) / all runs x 100%.
- Headline: weekly yield (daily has too few runs, too noisy).
- Runs with missing sensors still count: label comes from the test, not the sensors.
- Expected overall: 93.4% (1463 / 1567). Fail rate 6.6%, ~1 in 15 -> imbalanced data.

## What this data can't tell us
- Sensors are anonymous: no mapping from sensor to machine or parameter,
  so we can't say WHICH machine/parameter to fix.
- No identifiers: without lot ID, wafer ID and tool ID we can't ask
  whether fails cluster on one lot, one wafer position or one tool/chamber.
- A sensor that differs between pass and fail is a lead, not a cause:
  a third factor (e.g. a bad tool or material lot) could drive both,
  or the sensor may be reacting to the problem.
- Short period (~3 months, 2008): no seasonal or long-term trends,
  and nothing about yield today.
- Label is only pass/fail: hides margin (marginal pass vs marginal fail)
  and fail bin / failure mode (which test it failed).

## Done for this stage (A0 + T1)
- One command: `docker compose up`
- Result: raw measurements + raw labels tables in Postgres, both with run_id.
- Proof it's correct: 1,567 rows, overall yield 93.4%, ~590 sensor columns.
- Not in this stage: dbt (T2), Airflow (T3), CI (T4), no ML / failure prediction.
