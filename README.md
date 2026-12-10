SELECT
    start_time,
    query_id,
    execution_status,
    rows_inserted,
    REGEXP_SUBSTR(
        query_text, $$PATTERN[[:space:]]*=[[:space:]]*'([^']+)'$$,
        1, 1, 'ie', 1
    ) AS blob_pattern,
    error_message
FROM TABLE(RTX_RAW.INFORMATION_SCHEMA.QUERY_HISTORY(
    END_TIME_RANGE_START => TO_TIMESTAMP_LTZ('2026-12-08 12:55:00 -0500'),
    END_TIME_RANGE_END   => TO_TIMESTAMP_LTZ('2026-12-08 13:05:00 -0500'),
    RESULT_LIMIT => 10000,
    INCLUDE_CLIENT_GENERATED_STATEMENT => TRUE
))
WHERE query_text ILIKE '%COPY%INTO%'
  AND CONTAINS(
      UPPER(REPLACE(query_text, '"', '')),
      'RTX_RAW.ES_ESC_GRC.ARCHERSOX_FIN_SOX_DT_FINDINGS_CMS_STG'
  )
ORDER BY start_time;
