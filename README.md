# MetroPulse Berlin

MetroPulse Berlin turns the VBB public transit timetable into hourly departure counts for Berlin Hauptbahnhof. A scheduled Azure Data Factory pipeline preserves the original timetable and weather forecast in Azure Data Lake Storage Gen2, extracts the timetable, and checks stop IDs. After validation succeeds, ADF starts a serverless Azure Databricks job that writes the hourly counts to a Delta table.

![Hourly scheduled departures at Berlin Hauptbahnhof for the 28 November 2026 service day, including trips after midnight](docs/scheduled-departures.png)

The chart comes from the original local Python notebook, which counted **2,096 scheduled boarding departures** for the Saturday, 28 November 2026 service day. The analysis applies GTFS calendar exceptions, selects child stops and platforms under the station, and excludes departure rows where boarding is prohibited. Hours after midnight can belong to the same service day.

## Architecture

```mermaid
flowchart LR
    T[ADF schedule trigger] --> I
    C[Source configuration CSV] --> I[ADF ingestion: Lookup and ForEach]
    V[VBB timetable ZIP] --> I
    W[Open-Meteo forecast JSON] --> I
    I --> R[ADLS raw container]
    R -->|Read ZIP after successful ingestion| X[ADF ZIP extraction]
    X --> S[ADLS staging container]
    S -->|stops.txt| Q[ADF Mapping Data Flow]
    Q --> A[Accepted stops]
    Q --> B[Quarantined stops with rejection reason]
    Q -->|Activity succeeds| D[ADF Databricks Job activity]
    S -->|Same GTFS batch via Unity Catalog volume| J[Serverless PySpark notebook]
    D --> J
    J --> L[Delta hourly_departures table]
    S -.->|Download matching GTFS files| N[Local Python notebook]
    N --> H[Hourly departures chart]
```

`pl_metropulse_daily` waits for ingestion, extraction, and stop validation in order. The ingestion date and parent run ID identify the staged batch that validation and Databricks both use. The original ZIP and forecast remain in `raw`.

## Stop data quality

![Earlier parent pipeline run with successful ingestion, extraction, and stop validation](docs/adf-milestone-4-pipeline.png)

`df_validate_vbb_stops` reads staged `stops.txt`. A Conditional Split sends null, empty, or whitespace-only `stop_id` values to quarantine, with a `reject_reason` column. Records with a populated ID go to the accepted sink.

![Mapping Data Flow showing the accepted and quarantined branches](docs/adf-milestone-4-data-flow.png)

The checked-in sink definitions use shared fixture output folders. The recovery drill below documents how to configure per-run folders in ADF Studio. See the [validation and test guide](docs/milestone-4-data-quality.md).

## Failure, recovery, and alerting

The Azure recovery drill isolated each validation attempt’s outputs, forced a missing-file failure, reran validation after the fixture was uploaded, and tested Azure Monitor email delivery. [Reproduce the drill with the recovery runbook](docs/milestone-5-recovery-runbook.md).

## Scheduled ingestion and hourly departures

![Successful ADF parent pipeline run with source ingestion, VBB extraction, stop validation, and the hourly departures Databricks job](docs/adf-successful-daily-run.png)

All four activities succeeded in the captured run.

The ADF Schedule trigger supplies `ingestion_date` as a Berlin calendar date, using the scheduled execution time as the input. For a manual run, enter the intended batch date in `YYYY-MM-DD` format.

```text
@convertFromUtc(trigger().scheduledTime, 'W. Europe Standard Time', 'yyyy-MM-dd')
```

In ADF Studio, `Build_Hourly_Departures` runs after `Run_VBB_Validation_Stops` succeeds. It is an ADF **Databricks Job** activity that invokes a saved Databricks job whose Notebook task uses **Serverless** compute. The notebook reads the staged GTFS files through a Unity Catalog external volume, applies the timetable calendar and date exceptions, and counts boardable departures by station, service date, and service hour. It writes the results to the `hourly_departures` Delta table. [ADF Databricks Job activity](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-databricks-job).

| Job parameter | Value |
| --- | --- |
| `stops_folder` | `/Volumes/<catalog>/<schema>/<volume>/ingestion_date=<date>/run_id=<parent-run-id>/gtfs.zip/` when the volume points to the staged VBB GTFS root. Pass the extracted folder for the current batch using the parent run ID. |
| `service_date` | The GTFS service day to analyze, in `YYYY-MM-DD` format. Choose a date covered by the feed. |
| `station_id` | `de:11000:900003201` for Berlin Hauptbahnhof. |

`ingestion_date` tells ADF where it stored the batch. `service_date` tells the notebook which timetable day to count. When setting up scheduled hourly-departure runs from the exported configuration, also map the parent pipeline’s required `service_date` in the trigger. You can use the same Berlin date expression to analyze the day of ingestion.

## Troubleshooting the Azure run

| What happened | How I resolved it |
| --- | --- |
| ADF error `3201` rejected `Standard_D4_v5` when the Notebook activity tried to create a classic cluster. | I used the supported node types listed in the error to test other sizes. |
| `Standard_D4a_v4` hit a zero-vCPU family quota on Azure for Students. `Standard_D4s_v3` and `Standard_DS3_v2` returned `SkuNotAvailable` in Germany West Central. | The quota error showed a subscription limit, while `SkuNotAvailable` reported a capacity restriction. I moved the notebook to a saved serverless Databricks job and invoked it with ADF’s **Databricks Job** activity. |
| The ADF job picker kept loading while the Databricks workspace showed an empty jobs list. | I created and saved a Databricks job with a serverless Notebook task, tested it with **Run now**, then selected it in ADF. |
| The notebook had an empty `stops_folder` widget, and the sample table target returned `SCHEMA_NOT_FOUND`. | I passed the current batch path as an explicit job parameter and used an existing Unity Catalog schema for the Delta table. |
| The upstream `Validate_Stops` data flow returned error `149` with “Spark cluster not found.” | I restarted the ADF Data Flow debug session and reran the pipeline. For a recurring debug-session issue, **Debug → Use Activity Runtime** is another way to test the data flow. |

Use **ADF Monitor** to see which activity failed, and open the Databricks run link when the Job activity provides one. The Databricks task output can show a notebook traceback once the task starts. Compute events help diagnose failures during startup. [ADF data flow troubleshooting](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-guide).

## Run the Azure pipeline

The ADF definitions on `main` cover ingestion, extraction, and stop validation. The development branch contains the [schedule trigger export](https://github.com/MahtabSh/metropulse-berlin-adf/blob/feature/vbb-ingestion/adf/trigger/tr_metropulse_daily.json) and the [parent pipeline with the Job activity](https://github.com/MahtabSh/metropulse-berlin-adf/blob/feature/vbb-ingestion/adf/pipeline/pl_metropulse_daily.json). Set up the saved serverless job and bind your own linked service, Unity Catalog volume, and schema in Azure when reproducing the extended pipeline.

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
