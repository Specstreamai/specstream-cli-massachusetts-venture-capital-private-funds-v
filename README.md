# Massachusetts Venture Capital Private Funds v2 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **US Private Equity Venture and Hedge Funds v2 Directory** (256,342 total rows across US SEC Form ADV private fund lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Massachusetts Venture Capital Private Funds v2"
```

## Sample Schema

Columns: `entity_name`, `capital_category`, `focus_label`, `sponsor_name`, `location_label`, `domicile_label`, `assets_display`, `service_provider`, `source_url`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/us-private-fund-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
