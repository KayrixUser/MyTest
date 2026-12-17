

## 1. From source data to reporting

The daily SQL job builds the model and current scores. Separate jobs preserve trends and prepare stakeholder notifications. Arrows show dependencies unless the diagram specifies execution order.

```mermaid
flowchart TD
    A["Archer and Tanium"] --> C["C2S views and loaders"]
    B["Wiz, Splunk, Verdant and Workday LDAP"] --> C
    C --> D["Dimensions and factCyberEvents"]
    D --> E["Asset and package calculations"]
    D --> F["Server and cloud risk views"]
    E --> H["Server and network history"]
    E --> G["C2S dashboard"]
    F -->|Cloud| I["Wiz history"]
    F -->|Cloud| G
    H --> J["Power BI risk trends"]
    I --> J
    F --> K["IRAMP notices"]
    K --> L["Notification History View"]
    classDef source fill:#E5F1FD,stroke:#4380AF,color:#133A60
    classDef sql fill:#E2F5F1,stroke:#298576,color:#114E46
    classDef report fill:#153957,stroke:#153957,color:#FFFFFF
    classDef notify fill:#FFF1D5,stroke:#B17725,color:#65400B
    class A,B source
    class C,D,E,F,H,I sql
    class G,J,L report
    class K notify
```

The C2S Power BI report reads current server risk from the stored table `tbl_SAP_Riskscore`. IRAMP reads the separate `SAP_RiskScore` view. The Wiz view supplies cloud scores to reporting, history and IRAMP.

## 2. How each source enters C2S

ACP means the SQL Server database `ACP_Connection`. For LDAP, Wiz, Splunk and Verdant, Matillion publishes the corresponding Snowflake data to ACP. The Archer path below reflects the production API feed. Approval of the proposed Archer Snowflake migration was still pending.

```mermaid
flowchart LR
    A["Archer API"] --> B["Four ACP feeds"] --> B1["C2S reporting views"]
    B1 --> C["Package, hardware, POA&M and Global Trade dimensions"]
    B1 --> D["Package roles and saved email addresses"]
    E["Workday LDAP"] --> F["Snowflake to ACP via Matillion"]
    F --> G["ADEmailsFiltered"]
    G --> D
    H["Tanium"] --> I["Linked server views"]
    I --> I1["ACP sensor loaders"] --> J["Inactive accounts and authentication enforcement"]
    I --> K["Direct C2S views"] --> L["Authorized access and antivirus"]
    M["Wiz"] --> M1["Snowflake and Matillion"] --> N["ACP cloud projects"]
    N --> O["Wiz cloud dimension"]
    P["Splunk"] --> Q["Snowflake to ACP via Matillion"]
    Q --> R["ACP host snapshots"]
    R --> S["dimSplunk"]
    T["Verdant"] --> T1["Snowflake and Matillion"] --> U["ACP cATO and TLS"]
    U --> V["dimVerdant and dimTLSVerdant"]
    classDef source fill:#E5F1FD,stroke:#4380AF,color:#133A60
    classDef stage fill:#F0F4F8,stroke:#7891A6,color:#223F56
    classDef sql fill:#E2F5F1,stroke:#298576,color:#114E46
    class A,E,H,M,P,T source
    class B,B1,F,G,I,I1,K,M1,N,Q,R,T1,U stage
    class C,D,J,L,O,S,V sql
```

- **Archer and AD Email.** The four API inputs produce five dimensions. The production reporting views use ACP data. The upstream job names and exact completion times remain open. The additional package branch, `dimAuthorizationPackageUnfiltered`, exposes primary and alternate ISO, SA and ISSO addresses for IRAMP.
- **Tanium.** Both disabled-identifiers loaders read the Linux-named source. The intended Windows source and actual Windows coverage need confirmation.
- **Splunk.** The 3 a.m. SQL Agent job (server time) appends host snapshots and applies a five-day purge. Reporting uses retained history. The base health check reads the current landing table.
- **Verdant.** A missing cATO match gives feed-error code 2 for scanning, vulnerability age, TLS and TLS encryption, even when a TLS row exists.

## 3. How the daily SQL job runs

`C2S:Scheduled_Tasks_Daily_Z` starts at 4 a.m. SQL Server time. The numbered steps show execution order. Step 1 runs the import, Wiz load and fact build in one transaction. A failure can stop the job before either health email runs.

```mermaid
flowchart TD
    A["1 · Import dimensions"] --> B["Load Wiz from ACP"]
    B --> C["Build factCyberEvents"]
    C --> D{"Wiz keys valid?"}
    D -->|No| E["Roll back, log error and stop"]
    D -->|Yes| F["Commit and log counts"]
    F --> G["Process pending Wiz duplicates"]
    G -->|Pending rows| H["Wiz alert by RunID"]
    G --> I["2 · Build asset metrics"]
    I --> J["3 · Build package metrics and scores"]
    J --> K["4 · Log health checks"]
    K --> L["5 · Send feed status"]
    L --> M["6 · Send model status"]
    classDef sql fill:#E2F5F1,stroke:#298576,color:#114E46
    classDef gate fill:#E5F1FD,stroke:#4380AF,color:#133A60
    classDef warning fill:#FDE8E6,stroke:#BA5147,color:#762D25
    classDef notify fill:#FFF1D5,stroke:#B17725,color:#65400B
    class A,B,C,F,I,J,K sql
    class D gate
    class E warning
    class G,H,L,M notify
```

The Wiz loader excludes every project in a group sharing a SAP ID and records the group as pending. The later validation checks for NULL or duplicate SAP IDs in `Wiz_RiskScore`. A rollback also removes the transaction’s duplicate-log writes.

| Step | Stored output or procedure |
| --- | --- |
| 1 | `ImportDataIntoDimensionTables` runs first, then `usp_Load_WizCloudCompliance_From_ACP`. Finally `CreateFactCyberEvents` creates `tbl_C2Sreport_factCyberEvents`, exposed by `factCyberEvents`. |
| 2 | `CreateAssetCalculationTables` builds `tbl_C2Sreport_assetCalculationsServer` and `tbl_C2Sreport_assetCalculationsFRS` for servers and network devices. |
| 3 | `CreateSAPCalculationTables` builds `tbl_SAP_Calculations`, `tbl_SAP_Riskscore` and `tbl_SAP_FRS_Riskscore` for package metrics and current scores. |
| 4–6 | `sp_InsertBaseViewCheckLogs` writes `BaseViewCheckLogs`. The base and dimensions senders read the logs for separate health messages through `sp_C2SSendFailureNotificationsBase` and `sp_C2SSendFailureNotificationsDimensions`. |

**Scoring decision.** The reviewed server formula adds 30 points for `Unsuccessful_Logon_SAP` when code 3 means Data N/A. The owner still needs to confirm that treatment.

## 4. What Power BI reads

The four labeled arrows show selected Power BI model filters. The history branches show data movement through three independent writers. The report uses the SQL views listed in the table below for its trend matrices.

```mermaid
flowchart LR
    A["Authorization package"] -->|SAPID| F["factCyberEvents"]
    B["Hardware"] -->|HWID| F
    C["POA&Ms"] -->|POID| F
    D["Global Trade"] -->|GTID| F
    F --> G["C2S report visuals"]
    P["Asset metrics and current package results"] --> G
    Q["Server score table"] --> S["Server writer"]
    R["Network score table"] --> T["Network writer"]
    W["Wiz risk view"] --> U["Wiz writer"]
    S --> H["Server history view"]
    T --> I["Network history view"]
    U --> J["Wiz history view"]
    H --> K["Risk trends"]
    I --> K
    J --> K
    classDef dim fill:#E5F1FD,stroke:#4380AF,color:#133A60
    classDef sql fill:#E2F5F1,stroke:#298576,color:#114E46
    classDef history fill:#F0F4F8,stroke:#7891A6,color:#223F56
    classDef report fill:#153957,stroke:#153957,color:#FFFFFF
    class A,B,C,D dim
    class F,P,Q,R,W sql
    class S,T,U,H,I,J history
    class G,K report
```

**Counting rule.** The SQL fact starts with an inner join between packages and hardware, then left joins the remaining dimensions. A row represents a distinct combination of dimension keys. One asset may appear on several rows. The reviewed server and network cards count distinct nonblank package names and distinct business `Hardware_ID` values under their page filters, including a blank hardware value if present.

| History writer | History table | SQL view read by Power BI |
| --- | --- | --- |
| `sp_InsertHistoricalRiskScore` | `HistoricalSAPScore` | `HistoricalSapScoreView` |
| `InsertHistoricalFW_RT_SW_RiskScore` | `HistoricalFW_RT_SW_RiskScore` | `HistoricalNetworkScoreView` |
| `InsertHistoricalWizRiskScore` | `HistoricalWizRiskScore` | `HistoricalWizScoreView` |

The three SQL trend views use a rolling 90-day window. The Wiz history job runs in Testing first and proceeds to production on success. Risk Score Summary shows trends and current scores. The current score visual uses the maximum related score for each asset category in the visual filter context. Server SAPs and Network Device SAP show package and asset details. Global Trade requires an assessment ID for its SAP count. Business Summary uses a separate BU scorecard connection. The trigger for the hidden Data Feed Down warning remains unverified.

<details>
<summary>SQL fact build · 32 dimension keys and join rules</summary>

`CreateFactCyberEvents` writes these keys to `tbl_C2Sreport_factCyberEvents`. The SQL view `factCyberEvents` exposes the result. Hardware uses the inner join. All further dimensions use left joins. The two Verdant hostnames pass through `dbo.ParseStringValue` before matching.

| Dimension | Key in the fact table | Match |
| --- | --- | --- |
| `dimAuthorizationPackage` | `SAPID` | Starting set of authorization packages. |
| `dimHardware` | `HWID` | Inner join. Hardware authorization-package text matches a pattern containing the package name. |
| `dimPOAMs` | `POID` | Package name equals the POAM authorization package. |
| `dimSplunk` | `SPLUNKID` | Splunk hostname equals the Archer asset name. |
| `dimTaniumAV` | `AVID` | Device name equals the Archer asset name. |
| `dimVerdant` | `ATOID` | Parsed Verdant hostname equals the Archer asset name. |
| `dimWizCloudComplianceData` | `COID` | Package SAP_ID_RTN equals the Wiz SAPID. |
| `dimTLSVerdant` | `TLSID` | Parsed TLS hostname equals the Archer asset name. |
| `dimTaniumBannerSensor` | `TBID` | Device name equals the Archer asset name. |
| `dimGlobalTrade` | `GTID` | Authorization package name equals the Global Trade package. |
| `dimAuthorizationPackageUnfiltered` | `AUID` | Hardware authorization-package text matches a pattern containing the unfiltered package name. |
| `dimWirelessNetworksVisible` | `WVID` | Device name equals the Archer asset name. |
| `dimMergedSecurityPolicy` | `MSID` | Device name equals the Archer asset name. |
| `dimLinuxLocalPolicy` | `LPID` | Device name equals the Archer asset name. |
| `dimLocalUserDetails` | `UDID` | Device name equals the Archer asset name. |
| `dimInactivityLogon` | `ILID` | Device name equals the Archer asset name. |
| `dimLeastPrivilegeComplianceStatus` | `LEAID` | Device name equals the Archer asset name. |
| `dimTempPasswordComplianceStatus` | `TPID` | Device name equals the Archer asset name. |
| `dimNTPCompliance` | `NTPID` | Device name equals the Archer asset name. |
| `dimAuthenticationEnforcement` | `AEID` | Device name equals the Archer asset name. |
| `dimAuthorizedAccess` | `AAID` | Device name equals the Archer asset name. |
| `dimTLSCompliance` | `TRID` | Device name equals the Archer asset name. |
| `dimObscureFeedback` | `OFID` | Device name equals the Archer asset name. |
| `dimFIPSCryptography` | `FCID` | Device name equals the Archer asset name. |
| `dimBanner` | `BID` | Device name equals the Archer asset name. |
| `dimNonPrivilegedAccountPairing` | `NAID` | Device name equals the Archer asset name. |
| `dimPrivilegeEscalationValidation` | `PEID` | Device name equals the Archer asset name. |
| `dimSessionTermination` | `STID` | Device name equals the Archer asset name. |
| `dimInactiveAccounts` | `IAID` | Device name equals the Archer asset name. |
| `dimRemovableMediaControl` | `RMID` | Device name equals the Archer asset name. |
| `dimMobileDevices` | `MDID` | Device name equals the Archer asset name. |
| `dimPasswordEncryption` | `PPID` | Device name equals the Archer asset name. |

</details>

<details>
<summary>Power BI model · 12 business relationships, including 2 inactive pairs</summary>

These relationships apply to the captured Power BI model. The table counts each pair once, excludes local date tables and shows whether each relationship was active. For the two inactive pairs, use the indicated direction only when the relationship is activated.

| First endpoint | Second endpoint | Cardinality and filter direction | Active |
| --- | --- | --- | --- |
| `factCyberEvents[SAPID]` | `dimAuthorizationPackage[SAPID]` | Many to one, toward the fact | Yes |
| `factCyberEvents[HWID]` | `dimHardware[HWID]` | Many to one, toward the fact | Yes |
| `factCyberEvents[POID]` | `dimPOAMs[POID]` | Many to one, toward the fact | Yes |
| `factCyberEvents[SAPID]` | `SAP_Riskscore[SAPID]` | Many to one, toward the fact | Yes |
| `factCyberEvents[SAPID]` | `SAPCalculations[sapid]` | Many to one, toward the fact | Yes |
| `factCyberEvents[SAPID]` | `Wiz_RiskScore[SAPID]` | Many to one, toward the fact | Yes |
| `factCyberEvents[GTID]` | `dimGlobalTrade[GTID]` | Many to one, toward the fact | Yes |
| `Firewall_Router_Switch_SAP_Risk[SAPID]` | `dimAuthorizationPackage[SAPID]` | One to one, both directions | Yes |
| `Firewall_Router_Switch_SAP_Risk[SAPID]` | `SAP_Riskscore[SAPID]` | One to one, both directions when activated | No |
| `Firewall_Router_Switch_SAP_Risk[SAPID]` | `SAPCalculations[sapid]` | One to one, both directions when activated | No |
| `tbl_C2Sreport_assetCalculationsFRS[HWID]` | `dimHardware[HWID]` | One to one, both directions | Yes |
| `tbl_C2Sreport_assetCalculationsServer[HWID]` | `dimHardware[HWID]` | Many to one, from hardware to server calculations | Yes |

</details>

## 5. How IRAMP attempts reach Notification History

The captured initial, monthly and resend jobs were disabled. This diagram shows their configured behavior. Initial and monthly runs rebuild the shared snapshot. Resend can use the last committed snapshot.

```mermaid
flowchart TD
    A["SAP_RiskScore"] -->|CONNECTED| C["sp_CombineSAPWizRiskScore"]
    B["Wiz_RiskScore"] -->|CLOUD| C
    C --> D["tblSAP_Wiz_RiskScore"]
    E["Unfiltered package contacts"] --> F["IRAMP selection views"]
    D --> F
    F --> G["Initial, monthly or resend procedure"]
    G -->|Mail request| H["Database Mail"]
    G -->|Attempt log| I["Notifications"]
    I -->|Previous attempts| F
    I --> J["History and latest SQL views"]
    D --> J
    K["Standard package dimension"] --> J
    J --> L["Power BI Notification History View"]
    classDef sql fill:#E2F5F1,stroke:#298576,color:#114E46
    classDef dim fill:#E5F1FD,stroke:#4380AF,color:#133A60
    classDef report fill:#153957,stroke:#153957,color:#FFFFFF
    classDef notify fill:#FFF1D5,stroke:#B17725,color:#65400B
    class A,B,E,K dim
    class C,D,I,J sql
    class F,G,H notify
    class L report
```

- Initial selection uses `Medium_Notifications` and `High_Notifications`. Monthly and resend selection uses `IRAMP_Notifications`. Monthly and resend runs also summarize logged errors for IRAMP leads.
- Trace one attempt by `NotificationID` through `notificationPBIView` and `lastNotificationPBIView`. Confirm receipt through mail evidence. The daily health emails and Wiz duplicate alerts follow the separate paths in diagram 3.
- **Owner decision.** The snapshot can retain both server and cloud scores for one SAP. The reviewed attempt inserts omit `asset_type`. Confirm whether escalation history is shared or separate and which score controls the deadline.

-----------------------------------2nd


# C2S production data flow and risk reporting

**Production baseline · December 7, 2026**

C2S combines six data sources to report cyber risk by authorization package (SAP). Power BI shows current scores and trends for servers, network devices and cloud environments. Server and network details show the control status of individual assets. A separate process uses server and cloud scores to prepare IRAMP risk notices.

## Management summary

**Reporting.** SQL and Power BI agreed on 892 server SAPs, 66 network SAPs, 5,552 network assets and 860 Global Trade SAPs. The server asset card displayed only 15K. The exact count and the risk score values have yet to be reconciled.

**Operations.** The daily SQL Server job was scheduled for 4 a.m. server time. The December 4 mailbox check confirmed receipt of both daily health emails. All three IRAMP jobs were disabled when inspected. Their current status and delivery of individual risk notices remain unverified.

**Scope.** The review covered six C2S report pages, the business unit scorecard and the separate Notification History report. It accounted for 1,156 evidence rows, including 386 visible SQL objects. No database object was approved for removal.

### Decisions for review

| Area | Finding | Open decision |
| --- | --- | --- |
| IRAMP | One SAP can have separate server and cloud scores. The reviewed procedures record each attempt without the asset type. | Should each asset type have its own escalation history? If the history is shared, which score sets the deadline? |
| Server risk | The unsuccessful logon metric adds 30 points when its status is Data N/A (code 3). | Is the 30-point contribution intentional? |
| Tanium | The Windows and Linux inactive-account loaders both read a source named for Linux. | Which source should supply Windows records, and does the current feed cover them? |
| Archer migration | Business IDs matched on shared records across all four feeds. Record coverage, field values and dates differed. | Which differences are acceptable before the proposed Snowflake feed replaces the API? |
| Database cleanup | The `dimAssetCalculations` view failed to run. The local SQL check found no direct callers. | Should the view be repaired, retained or retired once other dependencies are known? |

## 1. From source systems to reporting

The daily build connects packages to hardware and adds security data. It calculates asset metrics first, then package metrics and risk scores. Separate jobs preserve scores for trends. IRAMP uses its own score snapshot and notice history.

```mermaid
flowchart TD
    A["Archer and Tanium"] --> C["C2S data import"]
    B["Wiz, Splunk, Verdant and Workday LDAP"] --> C
    C --> D["Package, asset and security data"]
    D --> E["Asset and package calculations"]
    D --> F["Server and cloud risk views"]
    E --> H["Server and network history"]
    E --> G["Current Power BI results"]
    F -->|Cloud| G
    F -->|Cloud| I["Wiz history"]
    H --> J["Power BI risk trends"]
    I --> J
    F --> K["IRAMP notice process"]
    K --> L["Notification History report"]
```

The current server score in Power BI comes from the stored table `tbl_SAP_Riskscore`. The IRAMP process reads the `SAP_RiskScore` view. The two paths can reflect different points in time.

## 2. Source data and controls

The SQL Server database `ACP_Connection` (ACP) receives most source data. Tanium uses linked server views for both its ACP loads and its direct connection to C2S. The production Archer path uses the API. The proposed Archer migration to Snowflake was still awaiting acceptance at the review date.

```mermaid
flowchart LR
    A["Archer API"] --> B["Four ACP feeds"]
    B --> C["Five Archer dimensions"]
    B --> D["Package roles"]
    E["Workday LDAP"] --> F["Snowflake to ACP via Matillion"]
    F --> G["Active email lookup"]
    G --> H["Saved package contacts"]
    D --> H
    I["Tanium"] --> J["ACP sensor loaders"]
    J --> K["Account controls"]
    I --> L["Direct linked server views"]
    L --> M["Device controls"]
    N["Wiz"] --> O["Snowflake to ACP via Matillion"]
    O --> P["Cloud projects and scores"]
    Q["Splunk"] --> R["Snowflake to ACP via Matillion"]
    R --> S["Host snapshots"]
    S --> T["Splunk reporting status"]
    U["Verdant"] --> V["Snowflake to ACP via Matillion"]
    V --> W["cATO and TLS data"]
```

| Source | Role in C2S | Effect on reporting |
| --- | --- | --- |
| Archer | Supplies authorization packages, hardware, plans of action and milestones (POA&Ms), and Global Trade assessments. | The package feed has separate reporting and contact branches. Four feeds produce five dimensions. |
| Workday LDAP | Matches active email addresses to the primary and alternate roles assigned in Archer. | The daily package import saves six address fields. Changes appear when the package import saves the updated directory data. |
| Tanium | ACP loaders supply inactive accounts and authentication enforcement. Direct views supply antivirus and authorized access data. | A sensor can feed the model even when a calculation assigns a fixed Data N/A status. |
| Wiz | Supplies cloud projects and security scores. | When several projects share one SAP ID, C2S excludes the entire group from the cloud dimension and logs each affected project. The SAP can remain in the report without a cloud score. |
| Splunk | Supplies host activity. The 3 a.m. SQL Server job appends snapshots and applies a five-day purge rule. | A host can appear in retained history while the latest feed is stale. The base check reads the current feed. |
| Verdant | cATO supplies scan status and vulnerability age. TLS Assets supplies TLS and encryption data. | A missing cATO match produces a feed error (code 2) for all four server metrics, even when a TLS record exists. |

The exact Archer extraction times and the directory snapshot available at import remain unconfirmed. Scheduled start times alone do not establish when upstream loads finished.

## 3. Daily processing and operational alerts

SQL Server Agent schedules `C2S:Scheduled_Tasks_Daily_Z` for **4 a.m. server time**. Step 1 imports dimensions, loads Wiz and builds the fact table in one transaction. The controller checks the resulting Wiz scores before committing the changes.

```mermaid
flowchart TD
    A["1. Import dimensions and load Wiz"] --> B["Build the fact table"]
    B --> C{"Wiz SAP IDs present and unique?"}
    C -->|No| D["Roll back changes and log the error"]
    C -->|Yes| E["Commit changes and record counts"]
    E --> F["Process pending Wiz alerts"]
    F -->|Conflicts logged| G["One alert per affected run"]
    F --> H["2. Calculate asset metrics"]
    H --> I["3. Calculate package metrics and risk"]
    I --> J["4. Log feed and model checks"]
    J --> K["5. Send source status"]
    K --> L["6. Send model status"]
```

- **Wiz alerts** identify duplicate project assignments. A rollback removes the associated log entries. If an alert submission fails after commit, it remains pending for retry.
- **Daily health emails** report source and model status separately. An early job failure can prevent both messages. Missing feeds, missing dates and stale inputs remain open test cases.
- **Source freshness** and **model freshness** measure different events. For example, the Splunk log checks elapsed hours while the base email accepts today or yesterday. A feed that is 26 hours old can still have yesterday’s date, so the log can flag a delay that the email misses.

## 4. Power BI reporting and trends

Each row in `factCyberEvents` represents a distinct combination of dimension keys. One asset can appear in several rows. The model uses package and hardware identifiers to connect the data, while the report counts distinct business values.

```mermaid
flowchart LR
    A["Authorization package"] -->|SAPID| F["factCyberEvents"]
    B["Hardware"] -->|HWID| F
    C["POA&Ms"] -->|POID| F
    D["Global Trade"] -->|GTID| F
    F --> G["Current report visuals"]
    P["Asset and package results"] --> G
    Q["Server scores"] --> S["Server history"]
    R["Network scores"] --> T["Network history"]
    W["Wiz scores"] --> U["Cloud history"]
    S --> H["Server trend view"]
    T --> I["Network trend view"]
    U --> J["Cloud trend view"]
    H --> K["Power BI risk trends"]
    I --> K
    J --> K
```

### Report coverage

| Report page | What it shows | How the result is calculated |
| --- | --- | --- |
| Business Summary | Business unit risk and trend | The linked scorecard uses the business unit report, which averages the combined score by package name. |
| Risk Score Summary | Current server, network and cloud risk, plus trends | The current visual takes the maximum score for each category under the active filters. Separate history views supply the trends. |
| Server SAPs | Windows, Linux and Unix server metrics | SAP Details uses package calculations. Asset Details uses server calculations. POA&M Details shows linked remediation records. |
| Network Device SAP | Firewall, router and switch metrics | Splunk Online uses the package key for SAP Details and the hardware key for Asset Details. |
| Global Trade | Packages with assessments | The SAP count applies package filters and requires an assessment ID. |
| Data Feed Down | A hidden warning over the business scorecard | The warning layout was verified. Its trigger and any link to SQL monitoring remain unconfirmed. |

**Counting rules.** The reviewed server and network cards count distinct nonblank package names for Total SAPs. Total Assets counts distinct `Hardware_ID` values, including one blank if present. The page filters determine which records qualify.

**Trend history.** Separate SQL jobs save server, network and cloud scores. Power BI reads a rolling 90-day window. Server and network views require a matching authorization package with C2S in the acronym. The cloud view reads its history table directly. The Wednesday Wiz job runs in Testing first and proceeds to production on success.

## 5. IRAMP notifications and history

The initial and monthly jobs rebuild a shared snapshot of server and cloud scores. The resend job can reuse the last committed snapshot. All three jobs were disabled at inspection. The diagram shows their configured behavior.

```mermaid
flowchart TD
    A["Server risk view"] -->|CONNECTED| C["Shared score snapshot"]
    B["Wiz risk view"] -->|CLOUD| C
    C --> D["IRAMP eligibility"]
    E["Saved package contacts"] --> D
    D --> F["Initial, monthly or resend procedure"]
    F -->|Mail request| G["Database Mail"]
    F -->|Attempt record| H["Notification log"]
    H -->|Prior attempts| D
    H --> I["History and latest notice views"]
    C --> I
    J["Reporting package dimension"] --> I
    I --> K["Power BI Notification History"]
```

**Recipients.** The procedures send notices to the information system owner (ISO) and system administrator (SA), with a copy to the information system security officer (ISSO). They apply alternate contact rules and log missing primary addresses. The September 9 comparison found 15,206 matching package, role and email combinations across 2,826 package rows in each of Development, Testing and Production. No expected mappings were missing and no unexpected mappings appeared.

**Escalation example.** A package with a server score of 650 and a cloud score of 750 would have two snapshot rows, one Medium and one High. The initial notice templates allow 60 days for Medium and 30 days for High. With a shared history, the choice of score would determine which deadline applies.

**Delivery evidence.** Notification History shows the score at the time of the attempt beside the current score. A recorded attempt or successful SQL job step does not establish inbox delivery. Individual delivery, the rule for tied latest attempts and the sent and failed measures remain unverified.

## 6. Database dependencies and change status

| Component | Review outcome |
| --- | --- |
| Shared IRAMP score snapshot | Retained. Three selection views and two Power BI reporting views use `tblSAP_Wiz_RiskScore`. |
| Onboarding data | Retained. The onboarding job and daily checks still use `dimNewOnboarded` after removal of the report page. |
| Asset calculations | The reviewed Power BI queries use the stored server and network calculation tables. The separate `dimAssetCalculations` view returned SQL errors 208 and 4413. Usage by Agent jobs, dynamic SQL, other databases, reports and external or manual extracts remains unverified. |
| Archer migration | Tests covered Authorization Package, Hardware, POA&Ms and Global Trade. Six package rows in the SQL export lacked usable IDs. Hardware package text differed on 6,401 shared records. Whether the source refresh cutoffs aligned remains unverified. |

---

## Technical reference

### Daily SQL procedures and outputs

| Step | Procedure | Main result |
| --- | --- | --- |
| 1 | `ImportDataIntoDimensionTables` | Rebuilds reporting dimensions and resolves package contacts. |
| 1 | `usp_Load_WizCloudCompliance_From_ACP` | Refreshes `dimWizCloudComplianceData` and logs conflicting project assignments. |
| 1 | `CreateFactCyberEvents` | Builds `tbl_C2Sreport_factCyberEvents`, exposed through `factCyberEvents`. |
| 2 | `CreateAssetCalculationTables` | Builds `tbl_C2Sreport_assetCalculationsServer` and `tbl_C2Sreport_assetCalculationsFRS`. |
| 3 | `CreateSAPCalculationTables` | Builds `tbl_SAP_Calculations`, `tbl_SAP_Riskscore` and `tbl_SAP_FRS_Riskscore`. |
| 4 | `sp_InsertBaseViewCheckLogs` | Records row counts and dates in `BaseViewCheckLogs`. |
| 5 | `sp_C2SSendFailureNotificationsBase` | Sends the source status summary. |
| 6 | `sp_C2SSendFailureNotificationsDimensions` | Sends the dimension status summary. |

The step 1 controller, `C2SExecuteAllProceduresWithTransactionAndLogging`, rejects missing or duplicate SAP IDs in `Wiz_RiskScore`. After the controller commits and records counts, the daily job calls `sp_WizCloudCompliance_DuplicateSAPID_Notifications` to process pending alerts by `RunID`.

The server score formula multiplies `Unsuccessful_Logon_SAP` by 10 when its assigned value is 3 (Data N/A). The resulting 30 points apply to this specific term.

### Current scores and history

| Asset category | Current Power BI model input | SQL source for history |
| --- | --- | --- |
| Server | `SAP_Riskscore` | `tbl_SAP_Riskscore` |
| Network | `Firewall_Router_Switch_SAP_Risk` | `tbl_SAP_FRS_Riskscore` |
| Cloud | `Wiz_RiskScore` | `Wiz_RiskScore` |

| History writer | History table | SQL view read by Power BI |
| --- | --- | --- |
| `sp_InsertHistoricalRiskScore` | `HistoricalSAPScore` | `HistoricalSapScoreView` |
| `InsertHistoricalFW_RT_SW_RiskScore` | `HistoricalFW_RT_SW_RiskScore` | `HistoricalNetworkScoreView` |
| `InsertHistoricalWizRiskScore` | `HistoricalWizRiskScore` | `HistoricalWizScoreView` |

### IRAMP data path

| Stage | SQL objects and behavior |
| --- | --- |
| Contacts | `ADEmailsFiltered` matches active users’ email addresses to Archer role IDs. `dimAuthorizationPackageUnfiltered` exposes the saved addresses. |
| Scores | `sp_CombineSAPWizRiskScore` reads `SAP_RiskScore` and `Wiz_RiskScore` and refreshes `tblSAP_Wiz_RiskScore`. The snapshot preserves CONNECTED and CLOUD rows. |
| Selection | `Medium_Notifications` and `High_Notifications` supply initial notices. `IRAMP_Notifications` supplies monthly and resend attempts. |
| Attempts | `Notifications` stores the SAP, score, risk band, stage, date and errors. The procedures omit `asset_type` when recording attempts. Monthly and resend jobs summarize failures for IRAMP leads. |
| Reporting | `notificationPBIView` and `lastNotificationPBIView` use the attempt log, the standard `dimAuthorizationPackage` dimension and the shared score snapshot. `NotificationID` identifies the attempt. |

The initial job names `sp_AutomatedInitialNotificationsFailures` in step 3. The captured inventory did not confirm that procedure. The monthly and resend jobs use `sp_AutomatedNotificationsFailures`.

### SQL fact table keys

The fact build uses 32 dimension keys. It starts with the package and hardware match, then uses left joins for all other dimensions. The Verdant hostname matches use `dbo.ParseStringValue`.

| Dimension | Fact key | Match rule |
| --- | --- | --- |
| `dimAuthorizationPackage` | `SAPID` | Starting package records. |
| `dimHardware` | `HWID` | Inner join on hardware package text containing the package name. |
| `dimPOAMs` | `POID` | Package name equals the POA&M authorization package. |
| `dimSplunk` | `SPLUNKID` | Splunk hostname equals the Archer asset name. |
| `dimVerdant` | `ATOID` | Parsed Verdant hostname equals the Archer asset name. |
| `dimWizCloudComplianceData` | `COID` | Package `SAP_ID_RTN` matches the Wiz SAP ID. |
| `dimTLSVerdant` | `TLSID` | Parsed TLS hostname equals the Archer asset name. |
| `dimGlobalTrade` | `GTID` | Authorization package name equals the Global Trade package. |
| `dimAuthorizationPackageUnfiltered` | `AUID` | Hardware package text contains the unfiltered package name. |

The remaining 23 dimensions match the device name to the Archer asset name.

| Dimension | Fact key |
| --- | --- |
| `dimTaniumAV` | `AVID` |
| `dimTaniumBannerSensor` | `TBID` |
| `dimWirelessNetworksVisible` | `WVID` |
| `dimMergedSecurityPolicy` | `MSID` |
| `dimLinuxLocalPolicy` | `LPID` |
| `dimLocalUserDetails` | `UDID` |
| `dimInactivityLogon` | `ILID` |
| `dimLeastPrivilegeComplianceStatus` | `LEAID` |
| `dimTempPasswordComplianceStatus` | `TPID` |
| `dimNTPCompliance` | `NTPID` |
| `dimAuthenticationEnforcement` | `AEID` |
| `dimAuthorizedAccess` | `AAID` |
| `dimTLSCompliance` | `TRID` |
| `dimObscureFeedback` | `OFID` |
| `dimFIPSCryptography` | `FCID` |
| `dimBanner` | `BID` |
| `dimNonPrivilegedAccountPairing` | `NAID` |
| `dimPrivilegeEscalationValidation` | `PEID` |
| `dimSessionTermination` | `STID` |
| `dimInactiveAccounts` | `IAID` |
| `dimRemovableMediaControl` | `RMID` |
| `dimMobileDevices` | `MDID` |
| `dimPasswordEncryption` | `PPID` |

### Power BI relationships

The model review identified 12 distinct relationships between named business tables. Ten were active and two were inactive. Local date tables are excluded.

| First table and field | Second table and field | Cardinality and filter direction | Active |
| --- | --- | --- | --- |
| `factCyberEvents[SAPID]` | `dimAuthorizationPackage[SAPID]` | Many to one, toward the fact | Yes |
| `factCyberEvents[HWID]` | `dimHardware[HWID]` | Many to one, toward the fact | Yes |
| `factCyberEvents[POID]` | `dimPOAMs[POID]` | Many to one, toward the fact | Yes |
| `factCyberEvents[SAPID]` | `SAP_Riskscore[SAPID]` | Many to one, toward the fact | Yes |
| `factCyberEvents[SAPID]` | `SAPCalculations[sapid]` | Many to one, toward the fact | Yes |
| `factCyberEvents[SAPID]` | `Wiz_RiskScore[SAPID]` | Many to one, toward the fact | Yes |
| `factCyberEvents[GTID]` | `dimGlobalTrade[GTID]` | Many to one, toward the fact | Yes |
| `Firewall_Router_Switch_SAP_Risk[SAPID]` | `dimAuthorizationPackage[SAPID]` | One to one, bidirectional | Yes |
| `Firewall_Router_Switch_SAP_Risk[SAPID]` | `SAP_Riskscore[SAPID]` | One to one, bidirectional when active | No |
| `Firewall_Router_Switch_SAP_Risk[SAPID]` | `SAPCalculations[sapid]` | One to one, bidirectional when active | No |
| `tbl_C2Sreport_assetCalculationsFRS[HWID]` | `dimHardware[HWID]` | One to one, bidirectional | Yes |
| `tbl_C2Sreport_assetCalculationsServer[HWID]` | `dimHardware[HWID]` | Many to one, from hardware to server calculations | Yes |



