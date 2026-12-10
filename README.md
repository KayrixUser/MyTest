WITH visible_columns AS (
    SELECT table_catalog, table_schema, table_name, column_name
    FROM RTX_RAW.INFORMATION_SCHEMA.COLUMNS
    UNION ALL
    SELECT table_catalog, table_schema, table_name, column_name
    FROM RTX_ENTERPRISESERVICES.INFORMATION_SCHEMA.COLUMNS
)
SELECT
    table_catalog AS database_name,
    table_schema,
    table_name,
    LISTAGG(IFF(column_name ILIKE ANY
        ('%FILE%NAME%', '%SOURCE%FILE%', '%FILE%PATH%', '%SOURCE%PATH%',
         '%SOURCE%URL%', 'JS_CURRENT_FILE'), column_name, NULL), ', ')
        AS file_columns,
    LISTAGG(IFF(column_name ILIKE ANY
        ('%RUN%ID%', '%BATCH%ID%', '%LOAD%ID%', '%TASK%ID%',
         '%EXECUTION%ID%'), column_name, NULL), ', ')
        AS possible_run_ids
FROM visible_columns
WHERE table_schema <> 'INFORMATION_SCHEMA'
GROUP BY table_catalog, table_schema, table_name
HAVING file_columns <> ''
ORDER BY IFF(possible_run_ids <> '', 0, 1), table_catalog, table_schema, table_name;
