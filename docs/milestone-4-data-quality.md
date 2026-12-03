# Milestone 4 · Validate VBB stops

The parent pipeline runs stop validation after ZIP extraction succeeds. New extraction runs put the files directly in the staged batch folder. Earlier snapshots may have a ZIP-named subfolder. Pass the actual folder containing `stops.txt` when testing one of those snapshots directly.

The data flow treats null, empty, and whitespace-only stop IDs as invalid. Valid rows go to `staging/_quality/validated/<validation-run-id>/`. Rejected rows go to `staging/_quality/quarantine/<validation-run-id>/` with `reject_reason=missing_stop_id`. Each validation attempt gets its own output folders. Both outputs use the factory's existing staging permissions.

## Test the fixture first

1. Upload `tests/fixtures/stops.txt` to `staging/_test/stops-fixture/stops.txt`.
2. Select the milestone branch in ADF Studio and choose **Validate all**. Open `pl_validate_vbb_stops`, enable **Data flow debug**, and run **Debug** with `stops_folder=_test/stops-fixture`. Mapping Data Flow uses billable Spark compute. Turn debug off when finished.
3. Open the `Validate_Stops` activity output. Under `runStatus.metrics`, look for `AcceptedStops.rowsWritten = 1` and `QuarantinedStops.rowsWritten = 1`. The source read count should be 2. Compare the source read count once to the sum of both sinks. A sink with zero rows can be absent from the metrics.
4. Open the rejected CSV and confirm the missing-ID row contains `missing_stop_id`. Confirm the accepted CSV contains `fixture-stop-1`.
5. After the fixture passes, debug `pl_metropulse_daily` with an ingestion date. Check that the new validation activity starts after extraction, record counts from the validation child run, and verify the original ZIP still exists in `raw`.

The fixture tests one quality rule. Passing it does not imply the dataset was checked for duplicate stop IDs, geographic bounds, or referential integrity.

[ADF data flow activity and monitoring](https://learn.microsoft.com/azure/data-factory/control-flow-execute-data-flow-activity)
