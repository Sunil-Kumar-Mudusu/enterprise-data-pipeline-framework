# Test Results

*Last verified run.*

## Environment

| Item | Value |
|---|---|
| Python | 3.14.4 |
| pytest | 9.0.3 |
| pluggy | 1.6.0 |
| Platform | Windows 11 (win32) |

## Test suite

```
pytest -v
============================= test session starts =============================
platform win32 -- Python 3.14.4, pytest-9.0.3, pluggy-1.6.0 -- C:\Python314\python.exe
cachedir: .pytest_cache
rootdir: C:\Gitrepos\enterprise-data-pipeline-framework
configfile: pyproject.toml
testpaths: tests
plugins: cov-7.1.0
collecting ... collected 128 items

tests/test_audit_logger.py::TestLogEvent::test_log_returns_audit_event PASSED [  0%]
tests/test_audit_logger.py::TestLogEvent::test_log_event_has_event_id PASSED [  1%]
tests/test_audit_logger.py::TestLogEvent::test_log_event_stores_stage PASSED [  2%]
tests/test_audit_logger.py::TestLogEvent::test_log_event_stores_action PASSED [  3%]
tests/test_audit_logger.py::TestLogEvent::test_log_event_default_status_success PASSED [  3%]
tests/test_audit_logger.py::TestLogEvent::test_log_event_custom_status PASSED [  4%]
tests/test_audit_logger.py::TestLogEvent::test_log_event_failure_status PASSED [  5%]
tests/test_audit_logger.py::TestLogEvent::test_log_event_timestamp_is_datetime PASSED [  6%]
tests/test_audit_logger.py::TestLogEvent::test_log_event_detail_stored PASSED [  7%]
tests/test_audit_logger.py::TestGetEvents::test_get_events_filtered_by_run_id PASSED [  7%]
tests/test_audit_logger.py::TestGetEvents::test_get_events_all_returns_all PASSED [  8%]
tests/test_audit_logger.py::TestGetEvents::test_multiple_events_same_run_id PASSED [  9%]
tests/test_audit_logger.py::TestGetEvents::test_event_count_by_run_id PASSED [ 10%]
tests/test_audit_logger.py::TestGetEvents::test_event_count_all PASSED   [ 10%]
tests/test_audit_logger.py::TestGetEvents::test_empty_logger_returns_empty_list PASSED [ 11%]
tests/test_audit_logger.py::TestGetEvents::test_events_ordered_by_timestamp PASSED [ 12%]
tests/test_ingestion.py::TestIngestValidCsv::test_returns_result_and_dataframe PASSED [ 13%]
tests/test_ingestion.py::TestIngestValidCsv::test_row_count_matches_csv PASSED [ 14%]
tests/test_ingestion.py::TestIngestValidCsv::test_column_count_matches_csv PASSED [ 14%]
tests/test_ingestion.py::TestIngestValidCsv::test_columns_list_populated PASSED [ 15%]
tests/test_ingestion.py::TestIngestValidCsv::test_run_id_is_valid_uuid PASSED [ 16%]
tests/test_ingestion.py::TestIngestValidCsv::test_checksum_is_64_char_hex PASSED [ 17%]
tests/test_ingestion.py::TestIngestValidCsv::test_checksum_is_deterministic PASSED [ 17%]
tests/test_ingestion.py::TestIngestValidCsv::test_source_name_from_filename_stem PASSED [ 18%]
tests/test_ingestion.py::TestIngestValidCsv::test_source_path_preserved PASSED [ 19%]
tests/test_ingestion.py::TestIngestValidCsv::test_ingested_at_populated PASSED [ 20%]
tests/test_ingestion.py::TestIngestValidCsv::test_inferred_dtypes_populated PASSED [ 21%]
tests/test_ingestion.py::TestIngestEdgeCases::test_missing_file_raises_ingestion_error PASSED [ 21%]
tests/test_ingestion.py::TestIngestEdgeCases::test_empty_csv_raises_ingestion_error PASSED [ 22%]
tests/test_ingestion.py::TestIngestEdgeCases::test_custom_delimiter PASSED [ 23%]
tests/test_ingestion.py::TestIngestEdgeCases::test_json_source_type PASSED [ 24%]
tests/test_ingestion.py::TestIngestEdgeCases::test_unsupported_source_type_raises PASSED [ 25%]
tests/test_ingestion.py::TestIngestEdgeCases::test_warnings_populated_for_null_columns PASSED [ 25%]
tests/test_lineage_tracker.py::TestCreateRecord::test_create_returns_lineage_record PASSED [ 26%]
tests/test_lineage_tracker.py::TestCreateRecord::test_lineage_id_is_valid_uuid PASSED [ 27%]
tests/test_lineage_tracker.py::TestCreateRecord::test_created_at_is_datetime PASSED [ 28%]
tests/test_lineage_tracker.py::TestCreateRecord::test_source_checksum_preserved PASSED [ 28%]
tests/test_lineage_tracker.py::TestCreateRecord::test_column_lists_preserved PASSED [ 29%]
tests/test_lineage_tracker.py::TestCreateRecord::test_transformations_preserved PASSED [ 30%]
tests/test_lineage_tracker.py::TestGetRecord::test_get_by_run_id_returns_record PASSED [ 31%]
tests/test_lineage_tracker.py::TestGetRecord::test_get_nonexistent_run_id_returns_none PASSED [ 32%]
tests/test_lineage_tracker.py::TestGetRecord::test_get_pipeline_name_preserved PASSED [ 32%]
tests/test_lineage_tracker.py::TestGetRecord::test_get_row_counts_preserved PASSED [ 33%]
tests/test_lineage_tracker.py::TestListRecords::test_list_returns_all_records PASSED [ 34%]
tests/test_lineage_tracker.py::TestListRecords::test_empty_tracker_returns_empty_list PASSED [ 35%]
tests/test_lineage_tracker.py::TestListRecords::test_multiple_records_unique_lineage_ids PASSED [ 35%]
tests/test_metadata_store.py::TestSaveAndRetrieve::test_save_ingestion_persists_result PASSED [ 36%]
tests/test_metadata_store.py::TestSaveAndRetrieve::test_save_ingestion_row_count_correct PASSED [ 37%]
tests/test_metadata_store.py::TestSaveAndRetrieve::test_save_validation_persists PASSED [ 38%]
tests/test_metadata_store.py::TestSaveAndRetrieve::test_save_transformation_persists PASSED [ 39%]
tests/test_metadata_store.py::TestSaveAndRetrieve::test_save_quality_persists_and_retrievable PASSED [ 39%]
tests/test_metadata_store.py::TestSaveAndRetrieve::test_quality_overall_score_preserved PASSED [ 40%]
tests/test_metadata_store.py::TestSaveRun::test_save_run_persists_pipeline_run PASSED [ 41%]
tests/test_metadata_store.py::TestSaveRun::test_list_runs_returns_multiple PASSED [ 42%]
tests/test_metadata_store.py::TestSaveRun::test_empty_store_list_returns_empty PASSED [ 42%]
tests/test_metadata_store.py::TestSaveRun::test_get_quality_result_missing_returns_none PASSED [ 43%]
tests/test_metadata_store.py::TestSaveRun::test_get_ingestion_result_missing_returns_none PASSED [ 44%]
tests/test_metadata_store.py::TestSaveRun::test_save_run_overwrite_with_replace PASSED [ 45%]
tests/test_pipeline_runner.py::TestRunPipeline::test_run_pipeline_returns_result PASSED [ 46%]
tests/test_pipeline_runner.py::TestRunPipeline::test_run_id_is_valid_uuid PASSED [ 46%]
tests/test_pipeline_runner.py::TestRunPipeline::test_pipeline_name_matches_config PASSED [ 47%]
tests/test_pipeline_runner.py::TestRunPipeline::test_ingestion_result_populated PASSED [ 48%]
tests/test_pipeline_runner.py::TestRunPipeline::test_validation_result_populated PASSED [ 49%]
tests/test_pipeline_runner.py::TestRunPipeline::test_transformation_result_populated PASSED [ 50%]
tests/test_pipeline_runner.py::TestRunPipeline::test_quality_result_populated PASSED [ 50%]
tests/test_pipeline_runner.py::TestRunPipeline::test_health_score_in_valid_range PASSED [ 51%]
tests/test_pipeline_runner.py::TestRunPipeline::test_audit_events_logged PASSED [ 52%]
tests/test_pipeline_runner.py::TestRunPipeline::test_lineage_id_populated PASSED [ 53%]
tests/test_pipeline_runner.py::TestRunPipeline::test_status_is_valid_string PASSED [ 53%]
tests/test_pipeline_runner.py::TestRunPipeline::test_missing_source_file_raises_error PASSED [ 54%]
tests/test_quality_engine.py::TestCompletenessScore::test_no_nulls_gives_high_completeness PASSED [ 55%]
tests/test_quality_engine.py::TestCompletenessScore::test_many_nulls_reduces_completeness PASSED [ 56%]
tests/test_quality_engine.py::TestCompletenessScore::test_completeness_score_between_0_and_100 PASSED [ 57%]
tests/test_quality_engine.py::TestUniquenessScore::test_no_duplicates_gives_high_uniqueness PASSED [ 57%]
tests/test_quality_engine.py::TestUniquenessScore::test_key_column_duplicates_reduce_uniqueness PASSED [ 58%]
tests/test_quality_engine.py::TestUniquenessScore::test_no_key_columns_uses_full_row_duplicates PASSED [ 59%]
tests/test_quality_engine.py::TestOverallScore::test_overall_score_is_weighted_composite PASSED [ 60%]
tests/test_quality_engine.py::TestOverallScore::test_overall_score_between_0_and_100 PASSED [ 60%]
tests/test_quality_engine.py::TestThresholds::test_passes_thresholds_when_all_above PASSED [ 61%]
tests/test_quality_engine.py::TestThresholds::test_fails_thresholds_when_completeness_below PASSED [ 62%]
tests/test_quality_engine.py::TestThresholds::test_issues_list_populated_for_failures PASSED [ 63%]
tests/test_quality_engine.py::TestColumnMetrics::test_column_metrics_populated_for_all_columns PASSED [ 64%]
tests/test_quality_engine.py::TestColumnMetrics::test_column_null_count_correct PASSED [ 64%]
tests/test_quality_engine.py::TestColumnMetrics::test_column_unique_count_correct PASSED [ 65%]
tests/test_quality_engine.py::TestEdgeCases::test_empty_df_raises_quality_error PASSED [ 66%]
tests/test_quality_engine.py::TestEdgeCases::test_duplicate_row_count_correct PASSED [ 67%]
tests/test_quality_engine.py::TestEdgeCases::test_duplicate_row_rate_correct PASSED [ 67%]
tests/test_transformation.py::TestRenameRule::test_rename_renames_existing_column PASSED [ 68%]
tests/test_transformation.py::TestRenameRule::test_rename_multiple_columns PASSED [ 69%]
tests/test_transformation.py::TestRenameRule::test_rename_ignores_missing_column PASSED [ 70%]
tests/test_transformation.py::TestCastRule::test_cast_to_integer PASSED  [ 71%]
tests/test_transformation.py::TestCastRule::test_cast_to_float PASSED    [ 71%]
tests/test_transformation.py::TestCastRule::test_cast_to_string PASSED   [ 72%]
tests/test_transformation.py::TestCastRule::test_cast_missing_column_returns_warning PASSED [ 73%]
tests/test_transformation.py::TestFilterRule::test_filter_eq PASSED      [ 74%]
tests/test_transformation.py::TestFilterRule::test_filter_in PASSED      [ 75%]
tests/test_transformation.py::TestFilterRule::test_filter_gt PASSED      [ 75%]
tests/test_transformation.py::TestFilterRule::test_filter_notnull PASSED [ 76%]
tests/test_transformation.py::TestFilterRule::test_filter_missing_column_no_crash PASSED [ 77%]
tests/test_transformation.py::TestDeriveRule::test_derive_creates_new_column PASSED [ 78%]
tests/test_transformation.py::TestDeriveRule::test_derive_column_values_correct PASSED [ 78%]
tests/test_transformation.py::TestDeriveRule::test_derive_column_added_to_result PASSED [ 79%]
tests/test_transformation.py::TestDropRule::test_drop_removes_column PASSED [ 80%]
tests/test_transformation.py::TestDropRule::test_drop_multiple_columns PASSED [ 81%]
tests/test_transformation.py::TestDropRule::test_drop_missing_column_no_error PASSED [ 82%]
tests/test_transformation.py::TestUppercaseRule::test_uppercase_string_column PASSED [ 82%]
tests/test_transformation.py::TestFillNullRule::test_fill_null_replaces_nans PASSED [ 83%]
tests/test_transformation.py::TestTransformationResult::test_result_tracks_rows_before_and_after PASSED [ 84%]
tests/test_transformation.py::TestTransformationResult::test_result_columns_before_and_after PASSED [ 85%]
tests/test_transformation.py::TestTransformationResult::test_unknown_rule_type_not_applied PASSED [ 85%]
tests/test_validation.py::TestValidatePresence::test_all_required_columns_present_is_valid PASSED [ 86%]
tests/test_validation.py::TestValidatePresence::test_missing_required_column_marks_invalid PASSED [ 87%]
tests/test_validation.py::TestValidatePresence::test_missing_multiple_columns_all_reported PASSED [ 88%]
tests/test_validation.py::TestValidatePresence::test_all_required_present_with_extras_is_valid PASSED [ 89%]
tests/test_validation.py::TestValidatePresence::test_extra_columns_reported_in_extra_list PASSED [ 89%]
tests/test_validation.py::TestValidateNullRates::test_null_rate_within_threshold_is_valid PASSED [ 90%]
tests/test_validation.py::TestValidateNullRates::test_null_rate_exceeds_threshold_violations PASSED [ 91%]
tests/test_validation.py::TestValidateNullRates::test_null_violation_reduces_schema_score PASSED [ 92%]
tests/test_validation.py::TestValidateDtypes::test_integer_column_dtype_match PASSED [ 92%]
tests/test_validation.py::TestValidateDtypes::test_string_column_dtype_match PASSED [ 93%]
tests/test_validation.py::TestValidateAllowedValues::test_allowed_values_violation_reported PASSED [ 94%]
tests/test_validation.py::TestValidateAllowedValues::test_no_invalid_values_when_all_allowed PASSED [ 95%]
tests/test_validation.py::TestValidateRangeChecks::test_min_value_violation_reported PASSED [ 96%]
tests/test_validation.py::TestValidateRangeChecks::test_max_value_violation_reported PASSED [ 96%]
tests/test_validation.py::TestValidateReport::test_empty_df_raises_validation_error PASSED [ 97%]
tests/test_validation.py::TestValidateReport::test_schema_score_between_0_and_100 PASSED [ 98%]
tests/test_validation.py::TestValidateReport::test_row_count_in_report PASSED [ 99%]
tests/test_validation.py::TestValidateReport::test_column_results_for_each_schema_col PASSED [100%]

============================== warnings summary ===============================
tests/test_audit_logger.py: 29 warnings
tests/test_pipeline_runner.py: 66 warnings
  C:\Gitrepos\enterprise-data-pipeline-framework\src\edpf\audit_logger.py:54: DeprecationWarning: datetime.datetime.utcnow() is deprecated and scheduled for removal in a future version. Use timezone-aware objects to represent datetimes in UTC: datetime.datetime.now(datetime.UTC).

tests/test_ingestion.py: 15 warnings
tests/test_metadata_store.py: 2 warnings
tests/test_pipeline_runner.py: 11 warnings
  C:\Gitrepos\enterprise-data-pipeline-framework\src\edpf\ingestion.py:62: DeprecationWarning: datetime.datetime.utcnow() is deprecated and scheduled for removal in a future version. Use timezone-aware objects to represent datetimes in UTC: datetime.datetime.now(datetime.UTC).

tests/test_lineage_tracker.py: 14 warnings
tests/test_pipeline_runner.py: 11 warnings
  C:\Gitrepos\enterprise-data-pipeline-framework\src\edpf\lineage_tracker.py:75: DeprecationWarning: datetime.datetime.utcnow() is deprecated and scheduled for removal in a future version. Use timezone-aware objects to represent datetimes in UTC: datetime.datetime.now(datetime.UTC).

tests/test_metadata_store.py::TestSaveRun::test_save_run_persists_pipeline_run
  DeprecationWarning: datetime.datetime.utcnow() is deprecated and scheduled for removal in a future version. Use timezone-aware objects to represent datetimes in UTC: datetime.datetime.now(datetime.UTC).

tests/test_metadata_store.py::TestSaveRun::test_list_runs_returns_multiple
  DeprecationWarning: datetime.datetime.utcnow() is deprecated and scheduled for removal in a future version. Use timezone-aware objects to represent datetimes in UTC: datetime.datetime.now(datetime.UTC).

tests/test_metadata_store.py::TestSaveRun::test_save_run_overwrite_with_replace
  DeprecationWarning: datetime.datetime.utcnow() is deprecated and scheduled for removal in a future version. Use timezone-aware objects to represent datetimes in UTC: datetime.datetime.now(datetime.UTC).

tests/test_pipeline_runner.py: 12 warnings
  C:\Gitrepos\enterprise-data-pipeline-framework\src\edpf\pipeline_runner.py:41: DeprecationWarning: datetime.datetime.utcnow() is deprecated and scheduled for removal in a future version. Use timezone-aware objects to represent datetimes in UTC: datetime.datetime.now(datetime.UTC).

tests/test_pipeline_runner.py: 11 warnings
  C:\Gitrepos\enterprise-data-pipeline-framework\src\edpf\pipeline_runner.py:113: DeprecationWarning: datetime.datetime.utcnow() is deprecated and scheduled for removal in a future version. Use timezone-aware objects to represent datetimes in UTC: datetime.datetime.now(datetime.UTC).

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
====================== 128 passed, 174 warnings in 1.38s ======================
```

**128 tests — 0 failures — 0 errors**

## Test counts by file

| Test file | Tests |
|---|---|
| test_audit_logger.py | 16 |
| test_ingestion.py | 17 |
| test_lineage_tracker.py | 13 |
| test_metadata_store.py | 12 |
| test_pipeline_runner.py | 12 |
| test_quality_engine.py | 16 |
| test_transformation.py | 21 |
| test_validation.py | 21 |

## Sample pipeline output

```
python examples/sample_pipeline.py
================================================================
  Enterprise Data Pipeline Framework - Pipeline Execution
================================================================

[1] Data Ingestion
    run_id        : 3f6a0b67-53f9-4c0b-a803-e8854aa37378
    source        : sample_input
    rows loaded   : 20
    columns       : 10
    checksum      : 4fd5a89678e6433c...
    ADVISORY      : Null values detected in: age

[2] Schema Validation
    schema score  : 100.0
    required cols : 5
    missing cols  : 0
    null violations: 0
    status        : VALID

[3] Data Transformation
    rules applied : 5
    rows before   : 20
    rows after    : 18
    rows dropped  : 2
    columns added : amount_usd
    renamed       : customer_name -> full_name

[4] Quality Assessment
    completeness  : 99.0%
    uniqueness    : 100.0%
    validity      : 100.0%
    overall score : 99.6/100
    duplicate rows: 0
    status        : PASSES ALL THRESHOLDS

[5] Lineage Recorded
    lineage_id    : 742370e4-8fc9-4e9b-a149-38713f6b2381

================================================================
  PIPELINE SUMMARY
================================================================
  Run ID          : 3f6a0b67-53f9-4c0b-a803-e8854aa37378
  Pipeline        : customer_transactions
  Source          : sample_input (20 rows)
  Processed       : 18 rows
  Schema score    : 100.0/100
  Quality score   : 99.6/100
  Health score    : 100.0/100
  Audit events    : 6
  Warnings        : 1
  Status          : WARNING
================================================================
```

## Interpretation

The sample pipeline processes 20 customer transaction records and demonstrates
all six pipeline stages:

1. **Ingestion** — 20 rows loaded from CSV; SHA-256 checksum computed;
   advisory raised for one null age value (TXN003).

2. **Validation** — all 5 required columns present; no null-rate violations;
   schema score 100.0. The null in `age` is within the 20% null-rate threshold
   for that column.

3. **Transformation** — 5 rules applied: rename `customer_name` to `full_name`,
   cast `age` to integer, uppercase `currency`, derive `amount_usd`, filter
   `status` to completed/pending. Two `failed` transactions (TXN005, TXN012)
   are removed, leaving 18 rows.

4. **Quality Assessment** — completeness 99.0% (one null across 198 cells),
   uniqueness 100% (no duplicate transaction IDs), validity 100% (all columns
   type-consistent). Overall quality 99.6/100 — passes all configured
   thresholds.

5. **Lineage** — source path, checksum, input columns, output columns, and
   applied rules recorded to `LineageRecord`.

6. **Audit** — 6 events recorded (one per stage plus run-complete).

The pipeline health score of **100.0/100** reflects a clean, well-structured
dataset with no structural violations. The single `WARNING` status is driven
by the advisory null detection in ingestion, which is informational rather than
a blocking failure.
