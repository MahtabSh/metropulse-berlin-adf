# Milestone 4 · Stop data quality

`Run_VBB_Validation_Stops` runs only after `Run_VBB_Extraction` succeeds. The parent passes `vbb/gtfs-static/ingestion_date=<date>/run_id=<parent-run-id>/gtfs.zip` as `stops_folder`. This is a directory inside `staging`. The dataset appends `stops.txt`.

For a small independent test, upload [the two-row fixture](../tests/fixtures/stops.txt) to `staging/_test/stops-fixture/stops.txt`. Run `pl_validate_vbb_stops` with `stops_folder=_test/stops-fixture`. If debugging in Studio, turn on Data Flow debug for the run and turn it off afterwards.

In the `Validate_Stops` activity output, look for one row written by `AcceptedStops` and one by `QuarantinedStops`. The rejected record should carry the reason in `reject_reason`. For a real feed, compare the input count with accepted plus rejected. A sink with no rows can be absent from the activity metrics.

The checked-in Milestone 4 sink paths are shared across runs. The validation checks the presence of a stop ID. Duplicate IDs and other GTFS quality rules are outside this check.

The [Milestone 5 runbook](milestone-5-recovery-runbook.md) explains how to isolate the outputs, test recovery, and configure a failure alert.
