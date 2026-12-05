WITH expected AS (
    SELECT m.pos, m.sql_field, m.snowflake_field
    FROM (VALUES
        (1, 'Content_ID', 'ARCHER_CONTENT_AUTHORIZATION_PACKAGE_CONTENT_ID'),
        (2, 'Last_Updated', 'ARCHER_CONTENT_AUTHORIZATION_PACKAGE_LAST_UPDATED'),
        (3, 'SAP_ID', 'SAP_ID'),
        (4, 'Authorization_Package_Name', 'AUTHORIZATION_PACKAGE_NAME'),
        (5, 'Acronym', 'ACRONYM'),
        (6, 'Operational_Status', 'OPERATIONAL_STATUS'),
        (7, 'Information_Classification', 'INFORMATION_CLASSIFICATION'),
        (8, 'ATOIATO_Date', 'ATOIATO_DATE'),
        (9, 'ATOIATO_Expiration_Date', 'ATOIATO_EXPIRATION_DATE'),
        (10, 'Connectivity', 'CONNECTIVITY'),
        (11, 'Information_Owner_IO', 'INFORMATION_OWNER_IO'),
        (12, 'Information_System_Owner_ISO', 'INFORMATION_SYSTEM_OWNER_ISO'),
        (13, 'Senior_Information_Systems_Security_Officer_SISSO', 'SENIOR_INFORMATION_SYSTEMS_SECURITY_OFFICER_SISSO'),
        (14, 'Authorizing_Official_AO', 'AUTHORIZING_OFFICIAL_AO'),
        (15, 'Information_System_Security_Officer_ISSO', 'INFORMATION_SYSTEM_SECURITY_OFFICER_ISSO'),
        (16, 'Security_Control_Assessor_SCA', 'SECURITY_CONTROL_ASSESSOR_SCA'),
        (17, 'Authorizing_Official_Designated_Representative_AODR', 'AUTHORIZING_OFFICIAL_DESIGNATED_REPRESENTATIVE_AODR'),
        (18, 'Package_Acronym', 'PACKAGE_ACRONYM'),
        (19, '_Compliant', 'PCT_COMPLIANT'),
        (20, 'HRC_Related_Package_Acronyms', 'HRC_RELATED_PACKAGE_ACRONYMS'),
        (21, 'SAP_ID_RTN', 'SAP_ID_RTN'),
        (22, 'Count_of_Controls_with_Open_POAMs', 'COUNT_OF_CONTROLS_WITH_OPEN_POAMS'),
        (23, 'Additional_Visibility', 'ADDITIONAL_VISIBILITY'),
        (24, 'Alternate_Information_System_Owner_ISO', 'ALTERNATE_INFORMATION_SYSTEM_OWNER_ISO'),
        (25, 'Alternate_Security_Control_Assessor_SCA', 'ALTERNATE_SECURITY_CONTROL_ASSESSOR_SCA'),
        (26, 'Alternate_Information_System_Security_Officer_ISSO', 'ALTERNATE_INFORMATION_SYSTEM_SECURITY_OFFICER_ISSO'),
        (27, 'Alternate_System_Administrator_SA', 'ALTERNATE_SYSTEM_ADMINISTRATOR_SA'),
        (28, 'Information_System_Security_Manager_ISSM', 'INFORMATION_SYSTEM_SECURITY_MANAGER_ISSM'),
        (29, 'System_Administrator_SA', 'SYSTEM_ADMINISTRATOR_SA'),
        (30, 'Entity', 'ENTITY_NAME'),
        (31, 'Business', 'BUSINESS_NAME'),
        (32, 'Information_Owner_IO_Name', 'INFORMATION_OWNER_IO_NAME_ONLY'),
        (33, 'Information_Owner_IO_UID', 'INFORMATION_OWNER_IO_ID_ONLY'),
        (34, 'Information_System_Owner_ISO_Name', 'INFORMATION_SYSTEM_OWNER_ISO_NAME_ONLY'),
        (35, 'Information_System_Owner_ISO_UID', 'INFORMATION_SYSTEM_OWNER_ISO_ID_ONLY'),
        (36, 'Senior_Information_Systems_Security_Officer_SISSO_Name', 'SENIOR_INFORMATION_SYSTEMS_SECURITY_OFFICER_SISSO_NAME_ONLY'),
        (37, 'Senior_Information_Systems_Security_Officer_SISSO_UID', 'SENIOR_INFORMATION_SYSTEMS_SECURITY_OFFICER_SISSO_ID_ONLY'),
        (38, 'Authorizing_Official_AO_Name', 'AUTHORIZING_OFFICIAL_AO_NAME_ONLY'),
        (39, 'Authorizing_Official_AO_UID', 'AUTHORIZING_OFFICIAL_AO_ID_ONLY'),
        (40, 'Information_System_Security_Officer_ISSO_Name', 'INFORMATION_SYSTEM_SECURITY_OFFICER_ISSO_NAME_ONLY'),
        (41, 'Information_System_Security_Officer_ISSO_UID', 'INFORMATION_SYSTEM_SECURITY_OFFICER_ISSO_ID_ONLY'),
        (42, 'Security_Control_Assessor_SCA_Name', 'SECURITY_CONTROL_ASSESSOR_SCA_NAME_ONLY'),
        (43, 'Security_Control_Assessor_SCA_UID', 'SECURITY_CONTROL_ASSESSOR_SCA_ID_ONLY'),
        (44, 'Authorizing_Official_Designated_Representative_AODR_Name', 'AUTHORIZING_OFFICIAL_DESIGNATED_REPRESENTATIVE_AODR_NAME_ONLY'),
        (45, 'Authorizing_Official_Designated_Representative_AODR_UID', 'AUTHORIZING_OFFICIAL_DESIGNATED_REPRESENTATIVE_AODR_ID_ONLY'),
        (46, 'Additional_Visibility_Name', 'ADDITIONAL_VISIBILITY_NAME_ONLY'),
        (47, 'Additional_Visibility_UID', 'ADDITIONAL_VISIBILITY_ID_ONLY'),
        (48, 'Alternate_Information_System_Owner_ISO_Name', 'ALTERNATE_INFORMATION_SYSTEM_OWNER_ISO_NAME_ONLY'),
        (49, 'Alternate_Information_System_Owner_ISO_UID', 'ALTERNATE_INFORMATION_SYSTEM_OWNER_ISO_ID_ONLY'),
        (50, 'Alternate_Security_Control_Assessor_SCA_Name', 'ALTERNATE_SECURITY_CONTROL_ASSESSOR_SCA_NAME_ONLY'),
        (51, 'Alternate_Security_Control_Assessor_SCA_UID', 'ALTERNATE_SECURITY_CONTROL_ASSESSOR_SCA_ID_ONLY'),
        (52, 'Alternate_Information_System_Security_Officer_ISSO_Name', 'ALTERNATE_INFORMATION_SYSTEM_SECURITY_OFFICER_ISSO_NAME_ONLY'),
        (53, 'Alternate_Information_System_Security_Officer_ISSO_UID', 'ALTERNATE_INFORMATION_SYSTEM_SECURITY_OFFICER_ISSO_ID_ONLY'),
        (54, 'Alternate_System_Administrator_SA_Name', 'ALTERNATE_SYSTEM_ADMINISTRATOR_SA_NAME_ONLY'),
        (55, 'Alternate_System_Administrator_SA_UID', 'ALTERNATE_SYSTEM_ADMINISTRATOR_SA_ID_ONLY'),
        (56, 'Information_System_Security_Manager_ISSM_Name', 'INFORMATION_SYSTEM_SECURITY_MANAGER_ISSM_NAME_ONLY'),
        (57, 'Information_System_Security_Manager_ISSM_UID', 'INFORMATION_SYSTEM_SECURITY_MANAGER_ISSM_ID_ONLY'),
        (58, 'System_Administrator_SA_Name', 'SYSTEM_ADMINISTRATOR_SA_NAME_ONLY'),
        (59, 'System_Administrator_SA_UID', 'SYSTEM_ADMINISTRATOR_SA_ID_ONLY'),
        (60, 'ConfirmedInArcher', 'ARCHER_CONTENT_AUTHORIZATION_PACKAGE_CONFIRMED_IN_ARCHER'),
        (61, 'Count_of_Controls', 'COUNT_OF_CONTROLS'),
        (62, 'Baseline_Recommendation', 'BASELINE_RECOMMENDATION'),
        (63, 'Control_Set_Version_Number', 'CONTROL_SET_VERSION_NUMBER'),
        (64, 'Stub_Entry_RTN', 'STUB_ENTRY_RTN'),
        (65, 'SAP_Inactive', 'SAP_INACTIVE'),
        (66, 'In_Continuous_Monitoring', 'IN_CONTINUOUS_MONITORING'),
        (67, 'Authorization_Package_Source', 'AUTHORIZATION_PACKAGE_SOURCE'),
        (68, 'First_Published', 'ARCHER_CONTENT_AUTHORIZATION_PACKAGE_FIRST_PUBLISHED')
    ) AS m(pos, sql_field, snowflake_field)
), actual AS (
    SELECT c.name AS actual_column, t.name AS native_type
    FROM ACP_Connection.sys.columns AS c
    JOIN ACP_Connection.sys.objects AS o ON o.object_id = c.object_id
    JOIN ACP_Connection.sys.schemas AS s ON s.schema_id = o.schema_id
    JOIN ACP_Connection.sys.types AS t ON t.user_type_id = c.user_type_id
    WHERE s.name = 'dbo' AND o.name = 'ArcherMetrics_AuthorizationPackage_PROD_All'
)
SELECT COUNT(a.actual_column) OVER () AS Actual_Columns,
       COUNT(e.pos) OVER () AS Expected_Fields,
       SUM(CASE WHEN e.pos IS NOT NULL AND a.actual_column IS NOT NULL THEN 1 ELSE 0 END)
           OVER () AS Mapped_Found,
       e.sql_field, e.snowflake_field, a.actual_column, a.native_type,
       CASE WHEN e.pos IS NULL THEN 'EXTRA'
            WHEN a.actual_column IS NULL THEN 'MISSING'
            ELSE 'PRESENT' END AS Column_Result
FROM expected AS e
FULL OUTER JOIN actual AS a ON UPPER(a.actual_column) = UPPER(e.sql_field)
ORDER BY CASE WHEN e.pos IS NOT NULL AND a.actual_column IS NULL THEN 0
              WHEN e.pos IS NOT NULL THEN 1 ELSE 2 END, e.pos, a.actual_column;

-- 2. Full row count and keys. Total_Rows should be the same on all three lines.
-- Total_Missing = database NULLs + empty/whitespace or literal NULL / backslash-N.
-- Duplicate count = populated rows beyond the first occurrence of each trimmed key.
-- SAP_ID is profiled separately; a repeat alone does not establish a business rule violation.
WITH field_values AS (
    SELECT v.field_name, v.raw_value
    FROM ACP_Connection.dbo.ArcherMetrics_AuthorizationPackage_PROD_All AS p
    CROSS APPLY (VALUES
        ('Content_ID', CONVERT(nvarchar(max), p.[Content_ID])),
        ('SAP_ID_RTN', CONVERT(nvarchar(max), p.[SAP_ID_RTN])),
        ('SAP_ID', CONVERT(nvarchar(max), p.[SAP_ID]))
    ) AS v(field_name, raw_value)
), cleaned AS (
    SELECT field_name, raw_value, TRIM(CHAR(9) + CHAR(10) + CHAR(13) + ' ' FROM raw_value) AS trimmed_value
    FROM field_values
), normalized AS (
    SELECT field_name, raw_value,
           CASE WHEN UPPER(trimmed_value) IN ('', 'NULL', '\N') THEN NULL
                ELSE trimmed_value END AS val
    FROM cleaned
), field_list AS (
    SELECT 'Content_ID' AS field_name
    UNION ALL SELECT 'SAP_ID_RTN' AS field_name
    UNION ALL SELECT 'SAP_ID' AS field_name
)
SELECT f.field_name, COUNT(n.field_name) AS Total_Rows,
       COUNT(n.field_name) - COUNT(n.raw_value) AS Database_Nulls,
       COUNT(n.raw_value) - COUNT(n.val) AS Blank_Or_Marker_Rows,
       COUNT(n.field_name) - COUNT(n.val) AS Total_Missing,
       COUNT(DISTINCT n.val COLLATE Latin1_General_100_BIN2) AS Distinct_Populated,
       COUNT(n.val) - COUNT(DISTINCT n.val COLLATE Latin1_General_100_BIN2) AS Extra_Duplicate_Rows
FROM field_list AS f
LEFT JOIN normalized AS n ON f.field_name = n.field_name
GROUP BY f.field_name
ORDER BY f.field_name;

-- 3. Are the nine restored fields and continuous monitoring populated?
-- Count across every source row. Zero and 'No' count as values.
-- Matching populated counts do not establish that the values match on the same IDs.
WITH field_values AS (
    SELECT v.field_name, v.raw_value
    FROM ACP_Connection.dbo.ArcherMetrics_AuthorizationPackage_PROD_All AS p
    CROSS APPLY (VALUES
        ('Alternate_Information_System_Owner_ISO', CONVERT(nvarchar(max), p.[Alternate_Information_System_Owner_ISO])),
        ('Alternate_Information_System_Owner_ISO_Name', CONVERT(nvarchar(max), p.[Alternate_Information_System_Owner_ISO_Name])),
        ('Alternate_Information_System_Owner_ISO_UID', CONVERT(nvarchar(max), p.[Alternate_Information_System_Owner_ISO_UID])),
        ('Count_of_Controls', CONVERT(nvarchar(max), p.[Count_of_Controls])),
        ('Baseline_Recommendation', CONVERT(nvarchar(max), p.[Baseline_Recommendation])),
        ('Control_Set_Version_Number', CONVERT(nvarchar(max), p.[Control_Set_Version_Number])),
        ('Stub_Entry_RTN', CONVERT(nvarchar(max), p.[Stub_Entry_RTN])),
        ('SAP_Inactive', CONVERT(nvarchar(max), p.[SAP_Inactive])),
        ('Authorization_Package_Source', CONVERT(nvarchar(max), p.[Authorization_Package_Source])),
        ('In_Continuous_Monitoring', CONVERT(nvarchar(max), p.[In_Continuous_Monitoring]))
    ) AS v(field_name, raw_value)
), cleaned AS (
    SELECT field_name, raw_value, TRIM(CHAR(9) + CHAR(10) + CHAR(13) + ' ' FROM raw_value) AS trimmed_value
    FROM field_values
), normalized AS (
    SELECT field_name, raw_value,
           CASE WHEN UPPER(trimmed_value) IN ('', 'NULL', '\N') THEN NULL
                ELSE trimmed_value END AS val
    FROM cleaned
), field_list AS (
    SELECT 'Alternate_Information_System_Owner_ISO' AS field_name
    UNION ALL SELECT 'Alternate_Information_System_Owner_ISO_Name' AS field_name
    UNION ALL SELECT 'Alternate_Information_System_Owner_ISO_UID' AS field_name
    UNION ALL SELECT 'Count_of_Controls' AS field_name
    UNION ALL SELECT 'Baseline_Recommendation' AS field_name
    UNION ALL SELECT 'Control_Set_Version_Number' AS field_name
    UNION ALL SELECT 'Stub_Entry_RTN' AS field_name
    UNION ALL SELECT 'SAP_Inactive' AS field_name
    UNION ALL SELECT 'Authorization_Package_Source' AS field_name
    UNION ALL SELECT 'In_Continuous_Monitoring' AS field_name
)
SELECT f.field_name, COUNT(n.field_name) AS Total_Rows,
       COUNT(n.field_name) - COUNT(n.raw_value) AS Database_Nulls,
       COUNT(n.raw_value) - COUNT(n.val) AS Blank_Or_Marker_Rows,
       COUNT(n.field_name) - COUNT(n.val) AS Total_Missing,
       COUNT(n.val) AS Populated_Rows
FROM field_list AS f
LEFT JOIN normalized AS n ON f.field_name = n.field_name
GROUP BY f.field_name
ORDER BY f.field_name;

-- 4. Check the date range, missing dates and unreadable dates.
-- SQL Last_Updated is text. Check its source format/session date settings if a date is ambiguous.
-- A maximum is a record value. Confirm refresh time and time zone separately.
WITH date_input AS (
    SELECT TRIM(CHAR(9) + CHAR(10) + CHAR(13) + ' ' FROM [Last_Updated]) AS update_text,
           [ConfirmedInArcher], [First_Published], [ATOIATO_Date], [ATOIATO_Expiration_Date]
    FROM ACP_Connection.dbo.ArcherMetrics_AuthorizationPackage_PROD_All
), src AS (
    SELECT CASE WHEN UPPER(update_text) IN ('', 'NULL', '\N') THEN NULL ELSE update_text END AS update_text_clean,
           TRY_CONVERT(datetime2, CASE WHEN UPPER(update_text) IN ('', 'NULL', '\N') THEN NULL ELSE update_text END) AS [Last_Updated],
           [ConfirmedInArcher], [First_Published], [ATOIATO_Date], [ATOIATO_Expiration_Date]
    FROM date_input
)
SELECT 'Last_Updated' AS Date_Field, COUNT(*) AS Total_Rows, COUNT(*) - COUNT(update_text_clean) AS Missing_Rows,
       COUNT([Last_Updated]) AS Readable_Rows, COUNT(update_text_clean) - COUNT([Last_Updated]) AS Unreadable_Rows,
       MIN([Last_Updated]) AS Earliest_Value, MAX([Last_Updated]) AS Latest_Value
FROM src
UNION ALL
SELECT 'ConfirmedInArcher' AS Date_Field, COUNT(*) AS Total_Rows, COUNT(*) - COUNT([ConfirmedInArcher]) AS Missing_Rows,
       COUNT([ConfirmedInArcher]) AS Readable_Rows, 0 AS Unreadable_Rows,
       MIN([ConfirmedInArcher]) AS Earliest_Value, MAX([ConfirmedInArcher]) AS Latest_Value
FROM src
UNION ALL
SELECT 'First_Published' AS Date_Field, COUNT(*) AS Total_Rows, COUNT(*) - COUNT([First_Published]) AS Missing_Rows,
       COUNT([First_Published]) AS Readable_Rows, 0 AS Unreadable_Rows,
       MIN([First_Published]) AS Earliest_Value, MAX([First_Published]) AS Latest_Value
FROM src
UNION ALL
SELECT 'ATOIATO_Date' AS Date_Field, COUNT(*) AS Total_Rows, COUNT(*) - COUNT([ATOIATO_Date]) AS Missing_Rows,
       COUNT([ATOIATO_Date]) AS Readable_Rows, 0 AS Unreadable_Rows,
       MIN([ATOIATO_Date]) AS Earliest_Value, MAX([ATOIATO_Date]) AS Latest_Value
FROM src
UNION ALL
SELECT 'ATOIATO_Expiration_Date' AS Date_Field, COUNT(*) AS Total_Rows, COUNT(*) - COUNT([ATOIATO_Expiration_Date]) AS Missing_Rows,
       COUNT([ATOIATO_Expiration_Date]) AS Readable_Rows, 0 AS Unreadable_Rows,
       MIN([ATOIATO_Expiration_Date]) AS Earliest_Value, MAX([ATOIATO_Expiration_Date]) AS Latest_Value
FROM src
ORDER BY Date_Field;

-- 5. Same IDs, same fields on both sides (small sample, based on the Dec 4 exports).
-- 866082 was shared with a package-name difference; 2216061 was SQL-only; 866850 was Snowflake-only.
-- Missing results here mean that source did not return the requested ID on this run.
SELECT [Content_ID] AS Content_ID,
       [SAP_ID_RTN] AS SAP_ID_RTN,
       [SAP_ID] AS SAP_ID,
       [Authorization_Package_Name] AS Authorization_Package_Name,
       [In_Continuous_Monitoring] AS In_Continuous_Monitoring,
       [Count_of_Controls] AS Count_of_Controls,
       [Baseline_Recommendation] AS Baseline_Recommendation,
       [Control_Set_Version_Number] AS Control_Set_Version_Number,
       [Last_Updated] AS Last_Updated
FROM ACP_Connection.dbo.ArcherMetrics_AuthorizationPackage_PROD_All
WHERE [Content_ID] IN ('866082', '2216061', '866850')
ORDER BY [Content_ID];




-------SF

WITH expected AS (
    SELECT column1 AS pos, column2 AS sql_field, column3 AS snowflake_field
    FROM VALUES
        (1, 'Content_ID', 'ARCHER_CONTENT_AUTHORIZATION_PACKAGE_CONTENT_ID'),
        (2, 'Last_Updated', 'ARCHER_CONTENT_AUTHORIZATION_PACKAGE_LAST_UPDATED'),
        (3, 'SAP_ID', 'SAP_ID'),
        (4, 'Authorization_Package_Name', 'AUTHORIZATION_PACKAGE_NAME'),
        (5, 'Acronym', 'ACRONYM'),
        (6, 'Operational_Status', 'OPERATIONAL_STATUS'),
        (7, 'Information_Classification', 'INFORMATION_CLASSIFICATION'),
        (8, 'ATOIATO_Date', 'ATOIATO_DATE'),
        (9, 'ATOIATO_Expiration_Date', 'ATOIATO_EXPIRATION_DATE'),
        (10, 'Connectivity', 'CONNECTIVITY'),
        (11, 'Information_Owner_IO', 'INFORMATION_OWNER_IO'),
        (12, 'Information_System_Owner_ISO', 'INFORMATION_SYSTEM_OWNER_ISO'),
        (13, 'Senior_Information_Systems_Security_Officer_SISSO', 'SENIOR_INFORMATION_SYSTEMS_SECURITY_OFFICER_SISSO'),
        (14, 'Authorizing_Official_AO', 'AUTHORIZING_OFFICIAL_AO'),
        (15, 'Information_System_Security_Officer_ISSO', 'INFORMATION_SYSTEM_SECURITY_OFFICER_ISSO'),
        (16, 'Security_Control_Assessor_SCA', 'SECURITY_CONTROL_ASSESSOR_SCA'),
        (17, 'Authorizing_Official_Designated_Representative_AODR', 'AUTHORIZING_OFFICIAL_DESIGNATED_REPRESENTATIVE_AODR'),
        (18, 'Package_Acronym', 'PACKAGE_ACRONYM'),
        (19, '_Compliant', 'PCT_COMPLIANT'),
        (20, 'HRC_Related_Package_Acronyms', 'HRC_RELATED_PACKAGE_ACRONYMS'),
        (21, 'SAP_ID_RTN', 'SAP_ID_RTN'),
        (22, 'Count_of_Controls_with_Open_POAMs', 'COUNT_OF_CONTROLS_WITH_OPEN_POAMS'),
        (23, 'Additional_Visibility', 'ADDITIONAL_VISIBILITY'),
        (24, 'Alternate_Information_System_Owner_ISO', 'ALTERNATE_INFORMATION_SYSTEM_OWNER_ISO'),
        (25, 'Alternate_Security_Control_Assessor_SCA', 'ALTERNATE_SECURITY_CONTROL_ASSESSOR_SCA'),
        (26, 'Alternate_Information_System_Security_Officer_ISSO', 'ALTERNATE_INFORMATION_SYSTEM_SECURITY_OFFICER_ISSO'),
        (27, 'Alternate_System_Administrator_SA', 'ALTERNATE_SYSTEM_ADMINISTRATOR_SA'),
        (28, 'Information_System_Security_Manager_ISSM', 'INFORMATION_SYSTEM_SECURITY_MANAGER_ISSM'),
        (29, 'System_Administrator_SA', 'SYSTEM_ADMINISTRATOR_SA'),
        (30, 'Entity', 'ENTITY_NAME'),
        (31, 'Business', 'BUSINESS_NAME'),
        (32, 'Information_Owner_IO_Name', 'INFORMATION_OWNER_IO_NAME_ONLY'),
        (33, 'Information_Owner_IO_UID', 'INFORMATION_OWNER_IO_ID_ONLY'),
        (34, 'Information_System_Owner_ISO_Name', 'INFORMATION_SYSTEM_OWNER_ISO_NAME_ONLY'),
        (35, 'Information_System_Owner_ISO_UID', 'INFORMATION_SYSTEM_OWNER_ISO_ID_ONLY'),
        (36, 'Senior_Information_Systems_Security_Officer_SISSO_Name', 'SENIOR_INFORMATION_SYSTEMS_SECURITY_OFFICER_SISSO_NAME_ONLY'),
        (37, 'Senior_Information_Systems_Security_Officer_SISSO_UID', 'SENIOR_INFORMATION_SYSTEMS_SECURITY_OFFICER_SISSO_ID_ONLY'),
        (38, 'Authorizing_Official_AO_Name', 'AUTHORIZING_OFFICIAL_AO_NAME_ONLY'),
        (39, 'Authorizing_Official_AO_UID', 'AUTHORIZING_OFFICIAL_AO_ID_ONLY'),
        (40, 'Information_System_Security_Officer_ISSO_Name', 'INFORMATION_SYSTEM_SECURITY_OFFICER_ISSO_NAME_ONLY'),
        (41, 'Information_System_Security_Officer_ISSO_UID', 'INFORMATION_SYSTEM_SECURITY_OFFICER_ISSO_ID_ONLY'),
        (42, 'Security_Control_Assessor_SCA_Name', 'SECURITY_CONTROL_ASSESSOR_SCA_NAME_ONLY'),
        (43, 'Security_Control_Assessor_SCA_UID', 'SECURITY_CONTROL_ASSESSOR_SCA_ID_ONLY'),
        (44, 'Authorizing_Official_Designated_Representative_AODR_Name', 'AUTHORIZING_OFFICIAL_DESIGNATED_REPRESENTATIVE_AODR_NAME_ONLY'),
        (45, 'Authorizing_Official_Designated_Representative_AODR_UID', 'AUTHORIZING_OFFICIAL_DESIGNATED_REPRESENTATIVE_AODR_ID_ONLY'),
        (46, 'Additional_Visibility_Name', 'ADDITIONAL_VISIBILITY_NAME_ONLY'),
        (47, 'Additional_Visibility_UID', 'ADDITIONAL_VISIBILITY_ID_ONLY'),
        (48, 'Alternate_Information_System_Owner_ISO_Name', 'ALTERNATE_INFORMATION_SYSTEM_OWNER_ISO_NAME_ONLY'),
        (49, 'Alternate_Information_System_Owner_ISO_UID', 'ALTERNATE_INFORMATION_SYSTEM_OWNER_ISO_ID_ONLY'),
        (50, 'Alternate_Security_Control_Assessor_SCA_Name', 'ALTERNATE_SECURITY_CONTROL_ASSESSOR_SCA_NAME_ONLY'),
        (51, 'Alternate_Security_Control_Assessor_SCA_UID', 'ALTERNATE_SECURITY_CONTROL_ASSESSOR_SCA_ID_ONLY'),
        (52, 'Alternate_Information_System_Security_Officer_ISSO_Name', 'ALTERNATE_INFORMATION_SYSTEM_SECURITY_OFFICER_ISSO_NAME_ONLY'),
        (53, 'Alternate_Information_System_Security_Officer_ISSO_UID', 'ALTERNATE_INFORMATION_SYSTEM_SECURITY_OFFICER_ISSO_ID_ONLY'),
        (54, 'Alternate_System_Administrator_SA_Name', 'ALTERNATE_SYSTEM_ADMINISTRATOR_SA_NAME_ONLY'),
        (55, 'Alternate_System_Administrator_SA_UID', 'ALTERNATE_SYSTEM_ADMINISTRATOR_SA_ID_ONLY'),
        (56, 'Information_System_Security_Manager_ISSM_Name', 'INFORMATION_SYSTEM_SECURITY_MANAGER_ISSM_NAME_ONLY'),
        (57, 'Information_System_Security_Manager_ISSM_UID', 'INFORMATION_SYSTEM_SECURITY_MANAGER_ISSM_ID_ONLY'),
        (58, 'System_Administrator_SA_Name', 'SYSTEM_ADMINISTRATOR_SA_NAME_ONLY'),
        (59, 'System_Administrator_SA_UID', 'SYSTEM_ADMINISTRATOR_SA_ID_ONLY'),
        (60, 'ConfirmedInArcher', 'ARCHER_CONTENT_AUTHORIZATION_PACKAGE_CONFIRMED_IN_ARCHER'),
        (61, 'Count_of_Controls', 'COUNT_OF_CONTROLS'),
        (62, 'Baseline_Recommendation', 'BASELINE_RECOMMENDATION'),
        (63, 'Control_Set_Version_Number', 'CONTROL_SET_VERSION_NUMBER'),
        (64, 'Stub_Entry_RTN', 'STUB_ENTRY_RTN'),
        (65, 'SAP_Inactive', 'SAP_INACTIVE'),
        (66, 'In_Continuous_Monitoring', 'IN_CONTINUOUS_MONITORING'),
        (67, 'Authorization_Package_Source', 'AUTHORIZATION_PACKAGE_SOURCE'),
        (68, 'First_Published', 'ARCHER_CONTENT_AUTHORIZATION_PACKAGE_FIRST_PUBLISHED')
), actual AS (
    SELECT COLUMN_NAME AS actual_column, DATA_TYPE AS native_type
    FROM RTX_ENTERPRISESERVICES.INFORMATION_SCHEMA.COLUMNS
    WHERE TABLE_SCHEMA = 'ES_ESC_GRC_PUBLISHED'
      AND TABLE_NAME = 'C2S_AUTHORIZATION_PACKAGE_ALL'
)
SELECT COUNT(a.actual_column) OVER () AS Actual_Columns,
       COUNT(e.pos) OVER () AS Expected_Fields,
       SUM(CASE WHEN e.pos IS NOT NULL AND a.actual_column IS NOT NULL THEN 1 ELSE 0 END)
           OVER () AS Mapped_Found,
       e.sql_field, e.snowflake_field, a.actual_column, a.native_type,
       CASE WHEN e.pos IS NULL THEN 'EXTRA'
            WHEN a.actual_column IS NULL THEN 'MISSING'
            ELSE 'PRESENT' END AS Column_Result
FROM expected AS e
FULL OUTER JOIN actual AS a ON a.actual_column = e.snowflake_field
ORDER BY CASE WHEN e.pos IS NOT NULL AND a.actual_column IS NULL THEN 0
              WHEN e.pos IS NOT NULL THEN 1 ELSE 2 END, e.pos, a.actual_column;

-- 2. Full row count and keys. Total_Rows should be the same on all three lines.
-- Total_Missing = database NULLs + empty/whitespace or literal NULL / backslash-N.
-- Duplicate count = populated rows beyond the first occurrence of each trimmed key.
-- SAP_ID is profiled separately; a repeat alone does not establish a business rule violation.
WITH field_values AS (
    SELECT field_name, raw_value
    FROM (
        SELECT TO_VARCHAR(ARCHER_CONTENT_AUTHORIZATION_PACKAGE_CONTENT_ID) AS "Content_ID",
           TO_VARCHAR(SAP_ID_RTN) AS "SAP_ID_RTN",
           TO_VARCHAR(SAP_ID) AS "SAP_ID"
        FROM RTX_ENTERPRISESERVICES.ES_ESC_GRC_PUBLISHED.C2S_AUTHORIZATION_PACKAGE_ALL
    ) AS p
    UNPIVOT INCLUDE NULLS (raw_value FOR field_name IN ("Content_ID", "SAP_ID_RTN", "SAP_ID"))
), cleaned AS (
    SELECT field_name, raw_value, TRIM(raw_value, ' ' || CHR(9) || CHR(10) || CHR(13)) AS trimmed_value
    FROM field_values
), normalized AS (
    SELECT field_name, raw_value,
           CASE WHEN UPPER(trimmed_value) IN ('', 'NULL', CHR(92) || 'N') THEN NULL
                ELSE trimmed_value END AS val
    FROM cleaned
), field_list AS (
    SELECT 'Content_ID' AS field_name
    UNION ALL SELECT 'SAP_ID_RTN' AS field_name
    UNION ALL SELECT 'SAP_ID' AS field_name
)
SELECT f.field_name, COUNT(n.field_name) AS Total_Rows,
       COUNT(n.field_name) - COUNT(n.raw_value) AS Database_Nulls,
       COUNT(n.raw_value) - COUNT(n.val) AS Blank_Or_Marker_Rows,
       COUNT(n.field_name) - COUNT(n.val) AS Total_Missing,
       COUNT(DISTINCT n.val) AS Distinct_Populated,
       COUNT(n.val) - COUNT(DISTINCT n.val) AS Extra_Duplicate_Rows
FROM field_list AS f
LEFT JOIN normalized AS n ON UPPER(f.field_name) = UPPER(n.field_name)
GROUP BY f.field_name
ORDER BY f.field_name;

-- 3. Are the nine restored fields and continuous monitoring populated?
-- Count across every source row. Zero and 'No' count as values.
-- Matching populated counts do not establish that the values match on the same IDs.
WITH field_values AS (
    SELECT field_name, raw_value
    FROM (
        SELECT TO_VARCHAR(ALTERNATE_INFORMATION_SYSTEM_OWNER_ISO) AS "Alternate_Information_System_Owner_ISO",
           TO_VARCHAR(ALTERNATE_INFORMATION_SYSTEM_OWNER_ISO_NAME_ONLY) AS "Alternate_Information_System_Owner_ISO_Name",
           TO_VARCHAR(ALTERNATE_INFORMATION_SYSTEM_OWNER_ISO_ID_ONLY) AS "Alternate_Information_System_Owner_ISO_UID",
           TO_VARCHAR(COUNT_OF_CONTROLS) AS "Count_of_Controls",
           TO_VARCHAR(BASELINE_RECOMMENDATION) AS "Baseline_Recommendation",
           TO_VARCHAR(CONTROL_SET_VERSION_NUMBER) AS "Control_Set_Version_Number",
           TO_VARCHAR(STUB_ENTRY_RTN) AS "Stub_Entry_RTN",
           TO_VARCHAR(SAP_INACTIVE) AS "SAP_Inactive",
           TO_VARCHAR(AUTHORIZATION_PACKAGE_SOURCE) AS "Authorization_Package_Source",
           TO_VARCHAR(IN_CONTINUOUS_MONITORING) AS "In_Continuous_Monitoring"
        FROM RTX_ENTERPRISESERVICES.ES_ESC_GRC_PUBLISHED.C2S_AUTHORIZATION_PACKAGE_ALL
    ) AS p
    UNPIVOT INCLUDE NULLS (raw_value FOR field_name IN ("Alternate_Information_System_Owner_ISO", "Alternate_Information_System_Owner_ISO_Name", "Alternate_Information_System_Owner_ISO_UID", "Count_of_Controls", "Baseline_Recommendation", "Control_Set_Version_Number", "Stub_Entry_RTN", "SAP_Inactive", "Authorization_Package_Source", "In_Continuous_Monitoring"))
), cleaned AS (
    SELECT field_name, raw_value, TRIM(raw_value, ' ' || CHR(9) || CHR(10) || CHR(13)) AS trimmed_value
    FROM field_values
), normalized AS (
    SELECT field_name, raw_value,
           CASE WHEN UPPER(trimmed_value) IN ('', 'NULL', CHR(92) || 'N') THEN NULL
                ELSE trimmed_value END AS val
    FROM cleaned
), field_list AS (
    SELECT 'Alternate_Information_System_Owner_ISO' AS field_name
    UNION ALL SELECT 'Alternate_Information_System_Owner_ISO_Name' AS field_name
    UNION ALL SELECT 'Alternate_Information_System_Owner_ISO_UID' AS field_name
    UNION ALL SELECT 'Count_of_Controls' AS field_name
    UNION ALL SELECT 'Baseline_Recommendation' AS field_name
    UNION ALL SELECT 'Control_Set_Version_Number' AS field_name
    UNION ALL SELECT 'Stub_Entry_RTN' AS field_name
    UNION ALL SELECT 'SAP_Inactive' AS field_name
    UNION ALL SELECT 'Authorization_Package_Source' AS field_name
    UNION ALL SELECT 'In_Continuous_Monitoring' AS field_name
)
SELECT f.field_name, COUNT(n.field_name) AS Total_Rows,
       COUNT(n.field_name) - COUNT(n.raw_value) AS Database_Nulls,
       COUNT(n.raw_value) - COUNT(n.val) AS Blank_Or_Marker_Rows,
       COUNT(n.field_name) - COUNT(n.val) AS Total_Missing,
       COUNT(n.val) AS Populated_Rows
FROM field_list AS f
LEFT JOIN normalized AS n ON UPPER(f.field_name) = UPPER(n.field_name)
GROUP BY f.field_name
ORDER BY f.field_name;

-- 4. Check the date range, missing dates and unreadable dates.
-- SQL Last_Updated is text. Check its source format/session date settings if a date is ambiguous.
-- A maximum is a record value. Confirm refresh time and time zone separately.
WITH src AS (
    SELECT
        ARCHER_CONTENT_AUTHORIZATION_PACKAGE_LAST_UPDATED AS "Last_Updated",
        ARCHER_CONTENT_AUTHORIZATION_PACKAGE_CONFIRMED_IN_ARCHER AS "ConfirmedInArcher",
        ARCHER_CONTENT_AUTHORIZATION_PACKAGE_FIRST_PUBLISHED AS "First_Published",
        ATOIATO_DATE AS "ATOIATO_Date",
        ATOIATO_EXPIRATION_DATE AS "ATOIATO_Expiration_Date"
    FROM RTX_ENTERPRISESERVICES.ES_ESC_GRC_PUBLISHED.C2S_AUTHORIZATION_PACKAGE_ALL
)
SELECT 'Last_Updated' AS Date_Field, COUNT(*) AS Total_Rows, COUNT(*) - COUNT("Last_Updated") AS Missing_Rows,
       COUNT("Last_Updated") AS Readable_Rows, 0 AS Unreadable_Rows,
       MIN("Last_Updated") AS Earliest_Value, MAX("Last_Updated") AS Latest_Value
FROM src
UNION ALL
SELECT 'ConfirmedInArcher' AS Date_Field, COUNT(*) AS Total_Rows, COUNT(*) - COUNT("ConfirmedInArcher") AS Missing_Rows,
       COUNT("ConfirmedInArcher") AS Readable_Rows, 0 AS Unreadable_Rows,
       MIN("ConfirmedInArcher") AS Earliest_Value, MAX("ConfirmedInArcher") AS Latest_Value
FROM src
UNION ALL
SELECT 'First_Published' AS Date_Field, COUNT(*) AS Total_Rows, COUNT(*) - COUNT("First_Published") AS Missing_Rows,
       COUNT("First_Published") AS Readable_Rows, 0 AS Unreadable_Rows,
       MIN("First_Published") AS Earliest_Value, MAX("First_Published") AS Latest_Value
FROM src
UNION ALL
SELECT 'ATOIATO_Date' AS Date_Field, COUNT(*) AS Total_Rows, COUNT(*) - COUNT("ATOIATO_Date") AS Missing_Rows,
       COUNT("ATOIATO_Date") AS Readable_Rows, 0 AS Unreadable_Rows,
       MIN("ATOIATO_Date") AS Earliest_Value, MAX("ATOIATO_Date") AS Latest_Value
FROM src
UNION ALL
SELECT 'ATOIATO_Expiration_Date' AS Date_Field, COUNT(*) AS Total_Rows, COUNT(*) - COUNT("ATOIATO_Expiration_Date") AS Missing_Rows,
       COUNT("ATOIATO_Expiration_Date") AS Readable_Rows, 0 AS Unreadable_Rows,
       MIN("ATOIATO_Expiration_Date") AS Earliest_Value, MAX("ATOIATO_Expiration_Date") AS Latest_Value
FROM src
ORDER BY Date_Field;

-- 5. Same IDs, same fields on both sides (small sample, based on the Dec 4 exports).
-- 866082 was shared with a package-name difference; 2216061 was SQL-only; 866850 was Snowflake-only.
-- Missing results here mean that source did not return the requested ID on this run.
SELECT ARCHER_CONTENT_AUTHORIZATION_PACKAGE_CONTENT_ID AS Content_ID,
       SAP_ID_RTN AS SAP_ID_RTN,
       SAP_ID AS SAP_ID,
       AUTHORIZATION_PACKAGE_NAME AS Authorization_Package_Name,
       IN_CONTINUOUS_MONITORING AS In_Continuous_Monitoring,
       COUNT_OF_CONTROLS AS Count_of_Controls,
       BASELINE_RECOMMENDATION AS Baseline_Recommendation,
       CONTROL_SET_VERSION_NUMBER AS Control_Set_Version_Number,
       ARCHER_CONTENT_AUTHORIZATION_PACKAGE_LAST_UPDATED AS Last_Updated
FROM RTX_ENTERPRISESERVICES.ES_ESC_GRC_PUBLISHED.C2S_AUTHORIZATION_PACKAGE_ALL
WHERE ARCHER_CONTENT_AUTHORIZATION_PACKAGE_CONTENT_ID IN (866082, 2216061, 866850)
ORDER BY ARCHER_CONTENT_AUTHORIZATION_PACKAGE_CONTENT_ID;


--------------------SQL SERVER Check
USE [C2S];

WITH targets AS (
    SELECT procedure_name
    FROM (VALUES
        (N'sp_C2S_Automated_IRAMP_Notifications'),
        (N'sp_C2S_IRAMP_InitialNotification'),
        (N'sp_C2S_IRAMP_Notifications_Resend'),
        (N'sp_C2S_HistoricalSapScore_Notifications'),
        (N'sp_AutomatedNotificationsFailures'),
        (N'sp_Send_Email')
    ) AS names(procedure_name)
),
procedures AS (
    SELECT t.procedure_name, p.object_id
    FROM targets AS t
    LEFT JOIN sys.procedures AS p
      ON p.schema_id = SCHEMA_ID(N'dbo') AND p.name = t.procedure_name
)
SELECT p.procedure_name,
       CASE WHEN p.object_id IS NULL THEN N'Not visible'
            ELSE N'Present' END AS procedure_status,
       COALESCE(m.match_type, N'No visible direct match') AS match_type,
       m.caller_or_job, m.step_id, m.step_database, m.job_enabled
FROM procedures AS p
OUTER APPLY (
    SELECT DISTINCT N'SQL dependency' AS match_type,
           QUOTENAME(OBJECT_SCHEMA_NAME(d.referencing_id)) + N'.' +
           QUOTENAME(OBJECT_NAME(d.referencing_id)) AS caller_or_job,
           CAST(NULL AS int) AS step_id, CAST(NULL AS sysname) AS step_database,
           CAST(NULL AS tinyint) AS job_enabled
    FROM sys.sql_expression_dependencies AS d
    WHERE d.referencing_class = 1 AND d.referenced_id = p.object_id

    UNION ALL

    SELECT N'Agent command text', j.name COLLATE DATABASE_DEFAULT,
           s.step_id, s.database_name COLLATE DATABASE_DEFAULT, j.enabled
    FROM msdb.dbo.sysjobsteps AS s
    JOIN msdb.dbo.sysjobs AS j ON j.job_id = s.job_id
    WHERE CHARINDEX(p.procedure_name, s.command COLLATE DATABASE_DEFAULT) > 0
) AS m
ORDER BY p.procedure_name, match_type, m.caller_or_job, m.step_id;







