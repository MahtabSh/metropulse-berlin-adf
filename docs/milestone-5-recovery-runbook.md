# Milestone 5 · Failure, recovery, and alerting

**Status: completed in Azure.** Use this runbook to reproduce the drill with the Milestone 4 stop validator and [two-row fixture](../tests/fixtures/stops.txt).

## 1. Isolate the output of each validation run

In ADF Studio, add a string parameter named `folder_path` to `ds_accepted_stops` and `ds_quarantined_stops`. Keep the file system set to `staging` and set **Directory** in each dataset to `@dataset().folder_path`. In `pl_validate_vbb_stops`, open the **Validate_Stops** activity and pass these values to the sink dataset parameters.

| Sink | `folder_path` |
| --- | --- |
| `AcceptedStops` | `@concat('_quality/validated/run_id=', pipeline().RunId)` |
| `QuarantinedStops` | `@concat('_quality/quarantine/run_id=', pipeline().RunId)` |

Use the validation pipeline’s run ID. Each attempt gets its own folders so its results can be inspected separately.

## 2. Fail once, then recover with the same input parameter

1. Pick a fresh folder inside `staging`, such as `_test/m5-recovery`. Leave `stops.txt` absent.
2. Run `pl_validate_vbb_stops` directly with `stops_folder=_test/m5-recovery`. In **ADF Studio → Monitor**, open the **Validate_Stops** activity and record the missing-file error.
3. Upload the fixture to `staging/_test/m5-recovery/stops.txt` and run the same pipeline with the same `stops_folder` value. Running the child directly keeps the input path fixed.
4. Verify the second run is **Succeeded**. The fixture should produce one accepted row and one quarantined row. Open the quarantined CSV and verify that it contains the `reject_reason` column. The output folders are scoped to this validation run’s ID.

## 3. Test an email alert

1. In the Azure portal, open the development Data Factory and go to **Monitoring → Alerts**. Create a rule for **Failed pipeline runs**, with **Total greater than 0**. Filter to `pl_validate_vbb_stops` if that dimension is available and attach an email action group.
2. Publish the current definitions from ADF Studio. After the alert rule is enabled, use **Trigger now** on `pl_validate_vbb_stops` with another unused folder, such as `_test/m5-alert-missing`.
3. Verify that the run failed, the alert fired in Azure Monitor, and the email arrived.

## Evidence to save

- The failed activity and its missing-file message.
- The successful recovery and both sink row counts.
- The fired Azure Monitor alert with account details and run IDs cropped from public screenshots.

Completion means the missing-file failure, successful recovery, and alert delivery have all been observed. [Microsoft’s ADF monitoring guide](https://learn.microsoft.com/azure/data-factory/monitor-data-factory)
