# MetroPulse Berlin

Azure Data Factory ingests the VBB timetable and an Open-Meteo forecast into Azure Data Lake Storage Gen2. The same run extracts the VBB ZIP into a staging container and retains the original archive. A separate Python notebook counts scheduled departures at Berlin Hauptbahnhof.

![Hourly scheduled departures at Berlin Hauptbahnhof for the 28 November 2026 service day, including trips after midnight](docs/scheduled-departures.png)

The notebook counted **2,096 scheduled boarding departures** for the Saturday, 28 November 2026 service day. It applies GTFS calendar exceptions, selects child stops and platforms under the station, and excludes departure rows where boarding is prohibited. Hours after midnight belong to the same service day.

## Architecture

```mermaid
flowchart LR
    C[Source configuration CSV] --> I[ADF ingestion: Lookup and ForEach]
    V[VBB timetable ZIP] --> I
    W[Open-Meteo forecast JSON] --> I
    I --> R[ADLS raw container]
    R -->|Read ZIP after successful ingestion| X[ADF ZIP extraction]
    X --> S[ADLS staging container]
    S -.->|Download matching GTFS files| N[Local Python notebook]
    N --> H[Hourly departures chart]
```

`pl_metropulse_daily` waits for `pl_ingest_sources` to finish before calling `pl_prepare_vbb_static`. Both child pipelines receive the ingestion date and parent run ID, so the extraction reads the archive created by that run. The notebook analyzes timetable data locally. The weather forecast is retained in `raw` for separate use.

## Run the Azure pipeline

1. Configure an Azure Data Factory and an ADLS Gen2 account with private `raw` and `staging` containers. Grant the factory's managed identity **Storage Blob Data Contributor** on both containers.
2. In ADF Studio, connect the development factory to this repository with `/adf` as the root. Point `ls_adls_metropulse` at your own storage account and use system-assigned managed identity. The public HTTP connection uses anonymous authentication.
3. Upload [`config/sources.csv`](config/sources.csv) to `raw/_config/sources.csv`. This file is read by the Lookup activity.
4. Validate the pipelines and run `pl_metropulse_daily` with an `ingestion_date` in `YYYY-MM-DD` format. Use **Debug** in Studio, or publish the definitions before using **Trigger now**.
5. Check the parent and child activity runs. In `raw`, find `gtfs.zip` and `weather.json` under their respective prefixes and `ingestion_date=…/run_id=…` folders. Check the corresponding VBB folder in `staging` for `stops.txt`, `trips.txt`, `stop_times.txt`, and the service calendar files. ADF may place them in a ZIP-named subfolder.

## Reproduce the chart

1. Place the extracted GTFS files in a local `data/` folder. Use the same feed snapshot to reproduce the published count, or update the notebook's `service_date` to one covered by your snapshot.
2. Install `pandas`, `matplotlib`, and `jupyterlab` in a Python environment. Open [`data-exploration.ipynb`](data-exploration.ipynb) in JupyterLab and run all cells.

The chart measures scheduled timetable entries. It does not measure live departures, ridership, or delay.

Data sources: [VBB GTFS datasets](https://unternehmen.vbb.de/digitale-services/datensaetze/) and [Open-Meteo forecast API](https://open-meteo.com/en/docs).
