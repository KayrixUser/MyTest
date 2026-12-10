# CMS dashboard refresh failure notification

**Issue Management, Verdant Surge and SOX Finance · All times Eastern**

At 1:30 p.m. each day, the **CMS Daily Refresh Failure Notification** flow checks whether the dashboard has the data expected for that day. It checks 12 objects daily. On Thursdays it also checks the reporting date on the SOX Finance file. When several objects fail, the team receives one email with a row for each affected object.

## From source to email


```mermaid
flowchart TD
    A["5 Archer tables"] --> V["Issue Management view"]
    V --> T["6:00 a.m. daily · Snowflake captures findings by business unit"]
    A --> H["Snowflake health view · expected date advances at 10:00 a.m."]
    V --> H
    T --> H
    G["5 Verdant Surge tables"] --> H
    F["Thursday midnight · planned SOX CSV delivery"] --> M["1:00 a.m. daily · Grady’s Matillion load"]
    M --> S["Curated SOX Finance table · source REPORTDATE"]
    S --> H
    S -.-> N["Thursday noon · separate SOX history snapshot"]
    H --> P["10:30 a.m. daily · Power BI imports the health result"]
    P --> Q{"1:30 p.m. daily · does Power Automate find a failure for today?"}
    Q -->|Yes| E["Send one email listing the affected objects"]
    Q -->|No| X["Finish without sending an email"]
```

**The two Snowflake tasks serve different purposes.** At 6:00 a.m. each day, `TASK_C2S_FINDING_TREND_HISTORY_DAILY` saves the count of findings and past-due findings by business unit. The alert checks those results. At noon on Thursdays, `TASK_C2S_SOX_FINANCE_TREND_HISTORY_WEEKLY` saves in-process SOX findings to `C2S_SOX_FINANCE_TREND_HISTORY` for historical reporting. The SOX alert reads the reporting date directly from the curated source, so it can evaluate the file during the morning Power BI refresh.

**The 10:00 a.m. cutoff is a date rule.** Before 10:00 a.m., the Snowflake health view uses yesterday as the expected date. From 10:00 a.m. onward it uses today. Power BI imports that result at its scheduled refresh. Power Automate later reads the imported result.

## Objects and fields

All objects below are in `RTX_ENTERPRISESERVICES.ES_ESC_GRC_CURATED` except the Issue Management and health views, which are in `RTX_ENTERPRISESERVICES.ES_ESC_GRC_PUBLISHED`.

### Issue Management and daily trend history

For each Archer table, Snowflake counts the rows and takes the latest available timestamp from `INSERT_DATE` and `UPDATE_DATE`. Power BI uses the individual table checks to identify which sources to list in the email.

| Source object | Fields supplied to the notification |
| --- | --- |
| `ARCHER_CONTENT_FINDINGS` | `FINDINGS_ROW_COUNT`, `FINDINGS_REFRESH_TS` |
| `ARCHER_CONTENT_BUSINESS` | `BUSINESS_ROW_COUNT`, `BUSINESS_REFRESH_TS` |
| `ARCHER_CONTENT_ENTITY` | `ENTITY_ROW_COUNT`, `ENTITY_REFRESH_TS` |
| `ARCHER_CONTENT_SUBORGANIZATION` | `SBU_ROW_COUNT`, `SBU_REFRESH_TS` |
| `ARCHER_WORKDAY_LDAP_USERS` | `LDAP_ROW_COUNT`, `LDAP_REFRESH_TS` |

| Object | Fields used | What the check looks for |
| --- | --- | --- |
| `C2S_ISSUES_MANAGEMENT_DATA` (published view) | `SOURCE_VIEW_ROW_COUNT` from a row count. `FINDING_ID`, `BUSINESS` and `ORIGINAL_EXPECTED_REMEDIATION_DATE` supply the comparison totals. | An empty view or a difference between current and saved totals by business unit. The view has no refresh date of its own. |
| `C2S_FINDING_TREND_HISTORY` (daily history) | `CAPTURE_DATE`, `BUSINESS_UNIT`, `TOTAL_FINDINGS`, `TOTAL_PAST_DUE_FINDINGS`, `INSERT_DATE` | A missing expected capture, a gap in the seven-day window, or a difference in today's total or past-due findings. The date shown in the email is the latest capture date. |

The daily task counts distinct finding IDs within each business unit. A finding is past due when its original expected remediation date is earlier than the capture date. The health view uses these same rules for its comparison. It records missing days in `MISSING_TREND_CAPTURE_DATES` and counts business-unit differences in `SOURCE_TREND_MISMATCH_COUNT`.

### Verdant Surge

The daily check reads five tables independently. In each table it counts the rows and takes the latest `UPDATE_DATE`, converting it from UTC to Eastern time before comparing dates. A table fails if it is empty, has no update timestamp, or its last update falls before the expected date.

| Source object | Eastern refresh date | Failure flag |
| --- | --- | --- |
| `VERDANT_SURGE_M1` | `SURGE_M1_REFRESH_DATE_ET` | `SURGE_M1_FAILED_FLAG` |
| `VERDANT_SURGE_M11` | `SURGE_M11_REFRESH_DATE_ET` | `SURGE_M11_FAILED_FLAG` |
| `VERDANT_SURGE_M4` | `SURGE_M4_REFRESH_DATE_ET` | `SURGE_M4_FAILED_FLAG` |
| `VERDANT_SURGE_M6` | `SURGE_M6_REFRESH_DATE_ET` | `SURGE_M6_FAILED_FLAG` |
| `VERDANT_SURGE_M8` | `SURGE_M8_REFRESH_DATE_ET` | `SURGE_M8_FAILED_FLAG` |

`SURGE_FAILED_COUNT`, `SURGE_FAILED_OBJECTS` and `SURGE_FAILED_DETAILS` carry the results forward. For example, if M1 and M8 fail, the email lists two rows, each with its own last refresh date.

### SOX Finance

Chris’s SOX export is planned for Thursday at midnight. Grady’s daily Matillion job starts at 1:00 a.m. It loads the available CSV into staging, updates the raw table and then updates the curated table. A daily load can pick up the same weekly file again. The CSV’s `ReportDate` tells the team which report actually arrived.

| Stage | Object or field | Use |
| --- | --- | --- |
| Source file | `ARCHER_FIN_SOX_DT_FINDINGS_CMS.csv` · `ReportDate` | Reporting timestamp supplied by the source |
| Snowflake staging and raw | `RTX_RAW.ES_ESC_GRC.ARCHERSOX_FIN_SOX_DT_FINDINGS_CMS_STG` → `RTX_RAW.ES_ESC_GRC.ARCHERSOX_FIN_SOX_DT_FINDINGS_CMS` | Matillion’s path from the file to the curated layer |
| Curated table | `ARCHERSOX_FIN_SOX_DT_FINDINGS_CMS.REPORTDATE` | Latest source reporting timestamp across the full table, exposed as `SOX_LATEST_REPORTDATE` |
| Weekly check | `SOX_CHECK_DUE_FLAG`, `EXPECTED_WINDOW_END_DATE` | When the flag is 1, Power BI compares the calendar date of the latest report with the expected Thursday date. |

**On Thursday**, a matching date passes. A blank or different date adds one **SOX FINANCE** row, even if every daily source passes. **On other days**, SOX is excluded and the daily checks run as usual.

## How Power BI and Power Automate build the email

1. **Snowflake** exposes one health result through `C2S_FINDING_TREND_HISTORY_REFRESH`. It includes the expected date, source counts and timestamps, missing trend dates, source-to-trend differences, Surge failures and the two SOX fields.
2. **Power BI** imports the view into `Alert - Failure Notification` in the **CMS - Failure Notification** semantic model. The calculated table `Alert - RefreshNotificationOutput` combines the daily checks with the Thursday SOX check. A failure produces five entries in order — refresh status, failed source objects, alert message, expected refresh date and last refresh details. An all-clear result produces zero entries.
3. **Power Automate** runs **Run Health Query** on the semantic model. It selects entries with `RefreshFailureFlag = 1` and orders them by `SortOrder`. The condition requires both failure entries and an **Expected Refresh Date equal to today in Eastern time**. This prevents an old result from sending yesterday’s alert again.
4. **Power Automate** runs **Format Refresh Details** and **Create HTML table**, then sends one Outlook email through **Send an email (V2)**. The three columns are **Source Objects**, **Expected Refresh Date** and **Last Refresh Date**. Any additional diagnostic, such as missing trend dates, appears below the table.

## What to check when an alert arrives

| If the email lists… | First check |
| --- | --- |
| An Archer or Verdant table | Check that table’s row count and latest source timestamp in Snowflake, then the upstream load for that table. |
| `C2S_ISSUES_MANAGEMENT_DATA` or `C2S_FINDING_TREND_HISTORY` | Check whether the published view returns rows and whether the 6:00 a.m. capture wrote the expected date. For a mismatch, compare total and past-due findings by business unit. |
| **SOX FINANCE** | Compare the Thursday CSV’s `ReportDate` with the curated table’s latest `REPORTDATE`. If they differ, trace Grady’s staging, raw and curated load. If they match but the date is unexpected, check the export date with the source owner. |

If an expected email is missing, check the Power BI refresh history first, then inspect **Run Health Query** in the 1:30 p.m. flow run. Zero entries mean the model returned no failures for its last imported result. Entries dated for a prior day explain why the flow skipped the email.


CMS refresh notification — source fields
The notification checks 12 objects daily and adds SOX FINANCE on Thursdays. These are the original Snowflake fields used to check freshness. All objects are in RTX_ENTERPRISESERVICES.ES_ESC_GRC_CURATED except the Issue Management view, which is in RTX_ENTERPRISESERVICES.ES_ESC_GRC_PUBLISHED.
Source table or view	Source fields used for refresh	How the check works
ARCHER_CONTENT_FINDINGS, ARCHER_CONTENT_BUSINESS, ARCHER_CONTENT_ENTITY, ARCHER_CONTENT_SUBORGANIZATION, ARCHER_WORKDAY_LDAP_USERS	INSERT_DATE, UPDATE_DATE	For each table, take the latest populated timestamp across both fields and all rows. Also check whether the table is empty.
VERDANT_SURGE_M1, VERDANT_SURGE_M11, VERDANT_SURGE_M4, VERDANT_SURGE_M6, VERDANT_SURGE_M8	UPDATE_DATE	For each table, convert its latest update from UTC to Eastern time. Flag the table if it is empty, the date is missing, or the date is earlier than expected.
C2S_ISSUES_MANAGEMENT_DATA (published view)	No timestamp used	COUNT(*) checks whether the view returns any rows.
C2S_FINDING_TREND_HISTORY	CAPTURE_DATE	Check that the expected daily capture exists and look for missing dates in the seven-day window. INSERT_DATE records when a row was written. The email shows the latest CAPTURE_DATE.
ARCHERSOX_FIN_SOX_DT_FINDINGS_CMS (SOX FINANCE)	REPORTDATE	On Thursday, compare the latest report date in Grady’s curated table with Thursday’s date. A blank or different date triggers the SOX alert. This field comes from ReportDate in the source CSV.


The trend check also verifies the numbers. It uses FINDING_ID, BUSINESS, and ORIGINAL_EXPECTED_REMEDIATION_DATE from the published Issue Management view to calculate total and past-due findings. It compares those counts with TOTAL_FINDINGS and TOTAL_PAST_DUE_FINDINGS for each BUSINESS_UNIT in the history table.
