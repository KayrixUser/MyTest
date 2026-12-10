
SELECT last_load_time,
       row_parsed AS rows_parsed,
       row_count AS rows_loaded,
       error_count,
       first_error_line_number,
       first_error_column_name,
       first_error_message
FROM TABLE(
    RTX_RAW_DEV.INFORMATION_SCHEMA.COPY_HISTORY(
        TABLE_NAME => 'RTX_RAW_DEV.ES_ESC_GRC.ARCHERSOX_FIN_SOX_DT_FINDINGS_CMS_STG',
        START_TIME => DATEADD('day', -2, CURRENT_TIMESTAMP())
    )
)
WHERE file_name LIKE '%2026-12-10%12_36_29.csv'
  AND status ILIKE 'Partially loaded'
ORDER BY last_load_time DESC;
