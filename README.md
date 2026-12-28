# Order Book Liquidity Analytics

Synthetic-data learning project built to prepare for the Keyrock internship. Not production or employer work.

## Problem
Reconstructed order book depth, spread and imbalance from event streams, measuring liquidity quality across venues with consistent definitions.

## Approach
- Computed markouts after fills to separate genuine spread capture from adverse selection, the core question in market making performance.
- Validated event sequencing and missing updates before analysis, because one dropped message can silently corrupt every downstream metric.

## Architecture
```mermaid
flowchart LR
 A[Synthetic records] --> B[Validation and deduplication]
 B --> C[Grouped analytics]
 C --> D[Summary and flags]
 B --> E[Monitoring: flagged rate]
```

## Run
`python3 main.py` and `python3 -m pytest -q`

## Metrics and monitoring
Accepted count, flagged identifiers, per-group count, total and mean. In production: freshness, flagged rate, latency and drift alerts.
