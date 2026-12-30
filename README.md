# Open Journal Bibliographic Transparency Index (OJBTI)

OJBTI v2.0 is a framework for assessing journal bibliographic transparency using observable records from open registries. PublishRadar is the reference implementation.

## OJBTI-Core and OJBTI-OA

- **OJBTI-Core** assesses bibliographic transparency using registry-observable evidence.
- **OJBTI-OA** assesses open-access evidence as a distinct component.

The framework follows a four-pillar OECD-JRC composite-indicator structure, organized as D1 through D4. Pillar definitions and scoring rules are governed by the OJBTI v2.0 methodology.

## Sources and governance

Sourcing is restricted to open registries: OpenAlex, Crossref, DOAJ, and DataCite. OJBTI scores do not use proprietary ranking products or subjective journal labels. See [the governance firewall](docs/governance-firewall.md).

## Census runs

`OJBTI_Global_Census_And_Validation_v2.ipynb` runs in Google Colab against the Google Drive folder `OJBTI_Research_v2`. Use the run artifacts to monitor progress:

- `status_log.txt` records run progress and status.
- `GEMINI_HANDOFF_REPORT.txt` contains handoff and validation notes.

Keep the existing Drive checkpoint paths, `.parquet` and `.csv.gz` schemas, and the eight-tab `OJBTI_Master_Dataset_v1.xlsx` contract unchanged while a census is running. Treat run logs as operational records, not as a substitute for completed validation.
