let
    // EDIT THESE TWO PATHS. Backslashes do not need doubling in Power Query M.
    SourceFile = "C:\SOX_Validation\SOX_CMS_SOURCE.csv",
    SnowflakeFile = "C:\SOX_Validation\SOX_CMS_SNOWFLAKE.csv",
    // Set true only after confirming the same input batch and full comparable scope.
    SameBatchAndScopeConfirmed = false,
    SourceEncoding = 65001,
    SnowflakeEncoding = 65001,
    CsvDelimiter = ",",
    KeyColumns = {"FINDING_ID"},
    // Optional, explicit semantic aliases: {{"Source column name", "FINDING_ID"}}.
    HeaderAliases = {},
    PreviewCharacters = 4000,

    NormalizeHeader = (s as text) as text =>
        Text.Upper(Text.Remove(Text.Trim(s),
            {" ", "_", "-", "#(tab)", "#(cr)", "#(lf)",
             Character.FromNumber(160), Character.FromNumber(65279)}), "en-US"),
    CanonicalHeader = (s as text) as text =>
        let n = NormalizeHeader(s),
            a = List.Select(HeaderAliases, each NormalizeHeader(_{0}) = n)
        in if List.Count(a) > 1 then error "Duplicate HeaderAliases entry."
           else if List.IsEmpty(a) then n else NormalizeHeader(a{0}{1}),
    Catalog = {
        {"FINDING_ID", "text"}, {"BUSINESS_UNIT_NAME", "text"},
        {"ORGANIZATION_NAME", "text"}, {"ENTITY_NAME", "text"},
        {"ENTITY", "text"}, {"ENTITY_TIER", "integer"},
        {"CONTROL_LIBRARY", "text"}, {"CYCLE", "text"},
        {"SUBCYCLE", "text"}, {"CONTROL_ID", "text"},
        {"REPORTING_YEAR", "integer"}, {"FISCAL_YEAR", "integer"},
        {"FINDING_TITLE", "text"}, {"FINDING", "text"},
        {"OVERALL_STATUS", "text"}, {"FINDING_SOURCE", "text"},
        {"FINDING_TYPE", "text"}, {"CRITICALITY", "text"},
        {"RECORD_CREATOR", "text"}, {"ASSIGNED_TO", "text"},
        {"REVIEWER", "text"}, {"SUBMIT_DATE", "date"},
        {"REVIEW_DATE", "date"}, {"COMMITTED_CLOSURE_DATE", "date"},
        {"REVISED_CLOSURE_DATE", "date"}, {"DATE_CREATED", "date"},
        {"DATE_CLOSED", "date"}, {"KEY_CONTROL", "text"},
        {"RTX_SOX_SCOPE", "text"}, {"TRACKING_ID", "text"},
        {"BU_ICFR_FINDING_CLASSIFICATION", "text"},
        {"RTX_ICFR_FINDING_CLASSIFICATION", "text"}, {"REPORTDATE", "timestamp"}
    },
    Expected = List.Transform(Catalog, each NormalizeHeader(_{0})),
    Metadata = List.Transform({"INSERT_DATE", "UPDATE_DATE", "CHECKSUM_VALUE"}, NormalizeHeader),
    KeyNames = if List.IsEmpty(KeyColumns) then error "KeyColumns cannot be empty."
               else List.Transform(KeyColumns, CanonicalHeader),
    Kind = (k as text) as text =>
        let p = List.PositionOf(Expected, k)
        in if p >= 0 then Catalog{p}{1}
           else if List.Contains({"INSERTDATE", "UPDATEDATE"}, k) then "timestamp" else "text",
    Label = (k as text) as text =>
        let p = List.PositionOf(Expected, k)
        in if p >= 0 then Catalog{p}{0} else k,
    AsTable = (r as list, columns as list) as table =>
        Table.FromRecords(r, columns, MissingField.UseNull),
    Preview = (v as nullable text) as nullable text =>
        if v = null then null else Text.Start(v, PreviewCharacters),
    Length = (v as nullable text) as nullable number => if v = null then null else Text.Length(v),
    IsBlankKey = (v as nullable text) as logical => if v = null then true else Text.Trim(v) = "",
    Digits = (s as text) as logical => s <> "" and Text.Select(s, {"0".."9"}) = s,

    ReadCsv = (path as text, encoding as number) as record =>
        let
            bytes = Binary.Buffer(File.Contents(path)),
            lines = List.Buffer(Lines.FromBinary(bytes,
                [QuoteStyle = QuoteStyle.Csv, CsvStyle = CsvStyle.QuoteAfterDelimiter,
                 Delimiter = CsvDelimiter, IncludeLineSeparators = false, Encoding = encoding])),
            // A final line terminator is not another data record.
            records = if not List.IsEmpty(lines) and List.Last(lines) = "" then List.RemoveLastN(lines, 1) else lines,
            widths = List.Buffer(List.Transform(records, each Table.ColumnCount(Csv.Document(_,
                [Delimiter = CsvDelimiter, QuoteStyle = QuoteStyle.Csv, CsvStyle = CsvStyle.QuoteAfterDelimiter])))),
            expectedWidth = if List.IsEmpty(widths) then error "CSV is empty: " & path else widths{0},
            bad = List.Select(List.Positions(widths), each widths{_} <> expectedWidth),
            checkedBytes = if List.IsEmpty(bad) then bytes else error Error.Record("CSV structure",
                "Wrong field count in " & path & "; CSV record " & Text.From(bad{0} + 1) &
                " has " & Text.From(widths{bad{0}}) & " fields; expected " & Text.From(expectedWidth) & ".", null),
            // Default QuoteStyle.Csv preserves commas/newlines inside quoted fields.
            parsed = Table.Buffer(Csv.Document(checkedBytes, null, CsvDelimiter, ExtraValues.Error, encoding)),
            raw = if Table.RowCount(parsed) <> List.Count(records) then
                      error "CSV record counts disagree; inspect blank/malformed records in " & path
                  else parsed,
            headers = if Table.IsEmpty(raw) then error "CSV is empty: " & path
                      else List.Transform(Record.FieldValues(raw{0}), each if _ = null then "" else Text.From(_)),
            names = List.Transform(headers, CanonicalHeader),
            validated = if List.Contains(names, "") then error "Blank/extra header in CSV: " & path
                        else if List.Count(names) <> List.Count(List.Distinct(names)) then
                            error "Headers collide after case/space/underscore normalization: " & path
                        else names,
            data = Table.RenameColumns(Table.Skip(raw, 1), List.Zip({Table.ColumnNames(raw), validated})),
            indexed = Table.AddIndexColumn(data, "__RECORD", 2, 1, Int64.Type)
        in [Data = Table.Buffer(indexed), Columns = validated, Headers = headers],
    SamePath = Text.Upper(Text.Replace(SourceFile, "/", "\"), "en-US") =
               Text.Upper(Text.Replace(SnowflakeFile, "/", "\"), "en-US"),
    S = if SamePath then error "Choose two different input files." else ReadCsv(SourceFile, SourceEncoding),
    T = ReadCsv(SnowflakeFile, SnowflakeEncoding),
    OriginalHeader = (f as record, k as text) as nullable text =>
        let p = List.PositionOf(f[Columns], k) in if p < 0 then null else f[Headers]{p},

    DateValue = (v as text) as date =>
        let formats = {"M/d/yyyy", "MM/dd/yyyy", "M/dd/yyyy", "MM/d/yyyy", "yyyy-MM-dd"},
            attempts = List.Transform(formats, each try Date.FromText(v, [Format = _, Culture = "en-US"])),
            good = List.Select(attempts, each not [HasError])
        in if List.IsEmpty(good) then error "Expected US M/d/yyyy or ISO yyyy-MM-dd date."
           else good{0}[Value],
    IntegerValue = (v as text) as text =>
        let negative = Text.StartsWith(v, "-"),
            body = if negative or Text.StartsWith(v, "+") then Text.Range(v, 1) else v,
            parts = Text.Split(body, "."), whole = parts{0},
            fractionOK = List.Count(parts) = 1 or
                (List.Count(parts) = 2 and Digits(parts{1}) and Text.Remove(parts{1}, {"0"}) = ""),
            significant = Text.TrimStart(whole, {"0"}),
            result = if significant = "" then "0" else (if negative then "-" else "") & significant
        in if not Digits(whole) or not fractionOK then error "Expected integer digits; no rounding is allowed."
           else result,
    TimestampValue = (v as text) as record =>
        let
            // Preserve fractions as text: no floating-point datetime rounding or timezone conversion.
            p = Text.Split(Text.Replace(v, "T", " "), " "),
            structure = if List.Count(p) < 2 or List.Count(p) > 3 then
                            error "Expected date and time, optionally AM/PM; timezone suffixes need an explicit rule."
                        else p,
            d = DateValue(structure{0}), tm = Text.Split(structure{1}, ":"),
            parts = if List.Count(tm) < 2 or List.Count(tm) > 3 then error "Invalid timestamp time." else tm,
            sec = if List.Count(parts) = 3 then Text.Split(parts{2}, ".") else {"0"},
            frac = if List.Count(sec) = 2 then sec{1} else "",
            validDigits = Digits(parts{0}) and Digits(parts{1}) and Digits(sec{0}) and
                List.Count(sec) <= 2 and (List.Count(sec) = 1 or (Digits(frac) and Text.Length(frac) <= 9)),
            h = if validDigits then Number.FromText(parts{0}, "en-US") else error "Invalid timestamp digits.",
            m = Number.FromText(parts{1}, "en-US"), ss = Number.FromText(sec{0}, "en-US"),
            suffix = if List.Count(structure) = 3 then Text.Upper(structure{2}, "en-US") else "",
            hour = if suffix = "" and h >= 0 and h < 24 then h
                   else if List.Contains({"AM", "PM"}, suffix) and h >= 1 and h <= 12 then
                       Number.Mod(h, 12) + (if suffix = "PM" then 12 else 0)
                   else error "Invalid hour, AM/PM suffix or timezone suffix.",
            pad = (n as number) as text => Text.PadStart(Text.From(n, "en-US"), 2, "0"),
            result = if m < 0 or m >= 60 or ss < 0 or ss >= 60 then error "Invalid minute/second."
                     else Date.ToText(d, [Format = "yyyy-MM-dd", Culture = "en-US"]) & " " &
                         pad(hour) & ":" & pad(m) & ":" & pad(ss) & "." & Text.PadEnd(frac, 9, "0")
        in [Value = result, Precision = if List.Count(parts) = 2 then "MINUTE" else "SECOND"],
    CanonicalValue = (v as nullable text, kind as text) as record =>
        if v = null or v = "" or kind = "text" then [Value = v, Precision = null, Error = null]
        else
            let attempt = try (
                    if kind = "date" then [Value = Date.ToText(DateValue(v), [Format = "yyyy-MM-dd", Culture = "en-US"]), Precision = null]
                    else if kind = "integer" then [Value = IntegerValue(v), Precision = null]
                    else TimestampValue(v)),
                // Force nested fields inside try, rather than allowing lazy errors to escape.
                forced = try if attempt[HasError] then error attempt[Error]
                             else Text.Length(attempt[Value][Value]) + (if attempt[Value][Precision] = null then 0 else 1)
            in if forced[HasError] then [Value = null, Precision = null,
                    Error = Record.FieldOrDefault(forced[Error], "Message", "Value could not be parsed.")]
               else [Value = attempt[Value][Value], Precision = attempt[Value][Precision], Error = null],

    AllColumns = List.Sort(List.Distinct(List.Combine({Expected, Metadata, S[Columns], T[Columns]}))),
    Schema = AsTable(List.Transform(AllColumns, (k) =>
        let a = List.Contains(S[Columns], k), b = List.Contains(T[Columns], k),
            expected = List.Contains(Expected, k), isMetadata = List.Contains(Metadata, k)
        in [FIELD = Label(k), SOURCE_HEADER = OriginalHeader(S, k), SNOWFLAKE_HEADER = OriginalHeader(T, k),
            DATA_RULE = Kind(k), STATUS =
                if expected and a and b then "COMPARE"
                else if isMetadata and not a and b then "TARGET_METADATA_NOT_RECONCILED"
                else if not a and not b then "MISSING_EXPECTED_COLUMN"
                else if a and not b then "MISSING_IN_SNOWFLAKE"
                else if not a and b then "MISSING_IN_SOURCE_OR_UNEXPECTED_TARGET"
                else "UNEXPECTED_COLUMN_REVIEW"]),
        {"FIELD", "SOURCE_HEADER", "SNOWFLAKE_HEADER", "DATA_RULE", "STATUS"}),
    Common = List.Intersect({S[Columns], T[Columns]}),
    SchemaIssues = Table.RowCount(Table.SelectRows(Schema, each not List.Contains(
        {"COMPARE", "TARGET_METADATA_NOT_RECONCILED"}, [STATUS]))),
    Prepare = (data as table) as table =>
        let a = Table.AddColumn(data, "__VALID_KEY", (r) => List.AllTrue(
                    List.Transform(KeyNames, (k) => not IsBlankKey(Record.FieldOrDefault(r, k, null)))), type logical),
            b = Table.AddColumn(a, "__KEY", (r) => if not r[__VALID_KEY] then null else
                    Text.FromBinary(Json.FromValue(List.Transform(KeyNames, (k) => Record.Field(r, k))), TextEncoding.Utf8), type nullable text),
            c = Table.AddColumn(b, "__DISPLAY_KEY", (r) => Text.Combine(List.Transform(KeyNames,
                    (k) => let v = Record.FieldOrDefault(r, k, null) in if v = null then "<NULL>" else v), " | "), type text)
        in Table.Buffer(c),
    SP = Prepare(S[Data]), TP = Prepare(T[Data]),
    DuplicateKeys = (data as table) as list =>
        let g = Table.Group(Table.SelectRows(data, each [__VALID_KEY]), {"__KEY"}, {{"N", each Table.RowCount(_), Int64.Type}})
        in Table.Column(Table.SelectRows(g, each [N] > 1), "__KEY"),
    SDuplicates = DuplicateKeys(SP), TDuplicates = DuplicateKeys(TP),
    AmbiguousKeys = List.Buffer(List.Distinct(List.Combine({SDuplicates, TDuplicates}))),
    KeyProblems = (data as table, side as text, ownDuplicates as list) as list =>
        List.Transform(Table.ToRecords(Table.SelectRows(data, each not [__VALID_KEY] or List.Contains(AmbiguousKeys, [__KEY]))),
            (r) => [SIDE = side, CSV_RECORD = r[__RECORD], RECORD_KEY = r[__DISPLAY_KEY], ISSUE =
                if not r[__VALID_KEY] then "BLANK_OR_MISSING_KEY"
                else if List.Contains(ownDuplicates, r[__KEY]) then "DUPLICATE_KEY"
                else "KEY_DUPLICATED_ON_OTHER_SIDE"]),
    KeyIssues = AsTable(List.Combine({KeyProblems(SP, "SOURCE", SDuplicates), KeyProblems(TP, "SNOWFLAKE", TDuplicates)}),
        {"SIDE", "CSV_RECORD", "RECORD_KEY", "ISSUE"}),
    GoodRows = (data as table) as table => Table.SelectRows(data, each [__VALID_KEY] and not List.Contains(AmbiguousKeys, [__KEY])),
    SG = GoodRows(SP), TG = GoodRows(TP),
    Pairs = Table.NestedJoin(SG, {"__KEY"}, TG, {"__KEY"}, "__TARGET", JoinKind.Inner),
    Missing = Table.NestedJoin(SG, {"__KEY"}, TG, {"__KEY"}, "__TARGET", JoinKind.LeftAnti),
    Extra = Table.NestedJoin(TG, {"__KEY"}, SG, {"__KEY"}, "__SOURCE", JoinKind.LeftAnti),
    PresenceReport = (data as table) as table => AsTable(List.Transform(Table.ToRecords(data), (r) =>
        [RECORD_KEY = r[__DISPLAY_KEY], CSV_RECORD = r[__RECORD],
         OVERALL_STATUS = Record.FieldOrDefault(r, "OVERALLSTATUS", null),
         RTX_ICFR_FINDING_CLASSIFICATION = Record.FieldOrDefault(r, "RTXICFRFINDINGCLASSIFICATION", null),
         REPORTDATE = Record.FieldOrDefault(r, "REPORTDATE", null)]),
        {"RECORD_KEY", "CSV_RECORD", "OVERALL_STATUS", "RTX_ICFR_FINDING_CLASSIFICATION", "REPORTDATE"}),

    Cells = Table.Buffer(AsTable(List.Combine(List.Transform(Table.ToRecords(Pairs), (r) =>
        let t = r[__TARGET]{0}
        in List.Transform(Common, (k) =>
            let a = Record.Field(r, k), b = Record.Field(t, k),
                ca = CanonicalValue(a, Kind(k)), cb = CanonicalValue(b, Kind(k)),
                issue = if ca[Error] <> null or cb[Error] <> null then "PARSE_ERROR"
                        else if ca[Value] <> cb[Value] then "VALUE_MISMATCH"
                        else if ca[Precision] <> cb[Precision] then "TIMESTAMP_PRECISION_REVIEW"
                        else if a = b then "EXACT_MATCH" else "FORMAT_ONLY",
                detail = if issue = "PARSE_ERROR" then Text.Combine(List.RemoveNulls({ca[Error], cb[Error]}), " | ")
                         else if issue = "TIMESTAMP_PRECISION_REVIEW" then "One timestamp omits seconds; precision requires confirmation."
                         else if issue = "FORMAT_ONLY" then "Same typed value; original representations preserved."
                         else if issue = "VALUE_MISMATCH" and a <> null and b <> null and Kind(k) = "text" and
                                 Text.Upper(Text.Trim(a), "en-US") = Text.Upper(Text.Trim(b), "en-US") then
                                 "Case/edge-whitespace difference. Not automatically accepted."
                         else null
            in [RECORD_KEY = r[__DISPLAY_KEY], FIELD = Label(k), ISSUE = issue,
                SOURCE_VALUE = Preview(a), SNOWFLAKE_VALUE = Preview(b),
                SOURCE_IS_NULL = a = null, SNOWFLAKE_IS_NULL = b = null,
                SOURCE_LENGTH = Length(a), SNOWFLAKE_LENGTH = Length(b),
                SOURCE_CSV_RECORD = r[__RECORD], SNOWFLAKE_CSV_RECORD = t[__RECORD], DETAIL = detail]))),
        {"RECORD_KEY", "FIELD", "ISSUE", "SOURCE_VALUE", "SNOWFLAKE_VALUE", "SOURCE_IS_NULL", "SNOWFLAKE_IS_NULL",
         "SOURCE_LENGTH", "SNOWFLAKE_LENGTH", "SOURCE_CSV_RECORD", "SNOWFLAKE_CSV_RECORD", "DETAIL"})),
    Differences = Table.SelectRows(Cells, each not List.Contains({"EXACT_MATCH", "FORMAT_ONLY"}, [ISSUE])),
    Formats = Table.SelectRows(Cells, each [ISSUE] = "FORMAT_ONLY"),

    Profile = (f as record, side as text) as list => List.Transform(f[Columns], (k) =>
        let vals = Table.Column(f[Data], k), present = List.RemoveNulls(vals),
            parsed = List.Transform(vals, each CanonicalValue(_, Kind(k))),
            lengths = List.Transform(present, each Text.Length(_))
        in [SIDE = side, FIELD = Label(k), TOTAL_ROWS = List.Count(vals),
            NULL_VALUES = List.Count(vals) - List.Count(present),
            EMPTY_STRINGS = List.Count(List.Select(present, each _ = "")),
            WHITESPACE_ONLY = List.Count(List.Select(present, each _ <> "" and Text.Trim(_) = "")),
            LITERAL_NULL_TEXT = List.Count(List.Select(present, each Text.Upper(Text.Trim(_), "en-US") = "NULL")),
            REPLACEMENT_CHARACTER_VALUES = List.Count(List.Select(present, each Text.Contains(_, Character.FromNumber(65533)))),
            DISTINCT_NON_NULL = List.Count(List.Distinct(present)),
            MAX_TEXT_LENGTH = if List.IsEmpty(lengths) then null else List.Max(lengths),
            TYPE_ERRORS = List.Count(List.Select(parsed, each [Error] <> null))]),
    ColumnProfile = Table.Buffer(AsTable(List.Combine({Profile(S, "SOURCE"), Profile(T, "SNOWFLAKE")}),
        {"SIDE", "FIELD", "TOTAL_ROWS", "NULL_VALUES", "EMPTY_STRINGS", "WHITESPACE_ONLY", "LITERAL_NULL_TEXT",
         "REPLACEMENT_CHARACTER_VALUES", "DISTINCT_NON_NULL", "MAX_TEXT_LENGTH", "TYPE_ERRORS"})),
    TypeErrorsFor = (f as record, side as text) as list =>
        List.Combine(List.Transform(Table.ToRecords(f[Data]), (r) =>
            List.RemoveNulls(List.Transform(List.Select(f[Columns], each Kind(_) <> "text"), (k) =>
                let v = Record.Field(r, k), p = CanonicalValue(v, Kind(k))
                in if p[Error] = null then null else [SIDE = side, CSV_RECORD = r[__RECORD],
                    FINDING_ID = Record.FieldOrDefault(r, "FINDINGID", null), FIELD = Label(k),
                    RAW_VALUE = Preview(v), DETAIL = p[Error]])))),
    TypeErrors = AsTable(List.Combine({TypeErrorsFor(S, "SOURCE"), TypeErrorsFor(T, "SNOWFLAKE")}),
        {"SIDE", "CSV_RECORD", "FINDING_ID", "FIELD", "RAW_VALUE", "DETAIL"}),
    LowerTrim = (v as nullable text) as text => if v = null then "" else Text.Lower(Text.Trim(v), "en-US"),
    BusinessCountsFor = (data as table, side as text) as record =>
        let rows = Table.ToRecords(data),
            active = (r as record) as logical => LowerTrim(Record.FieldOrDefault(r, "OVERALLSTATUS", null)) = "in process",
            sox = (r as record) as logical => LowerTrim(Record.FieldOrDefault(r, "RTXICFRFINDINGCLASSIFICATION", null)) = "sox deficiency"
        in [SIDE = side, TOTAL_ROWS = List.Count(rows),
            IN_PROCESS = List.Count(List.Select(rows, active)),
            RTX_SOX_DEFICIENCY = List.Count(List.Select(rows, sox)),
            IN_PROCESS_AND_RTX_SOX = List.Count(List.Select(rows, each active(_) and sox(_)))],
    BusinessCounts = AsTable({BusinessCountsFor(S[Data], "SOURCE"), BusinessCountsFor(T[Data], "SNOWFLAKE")},
        {"SIDE", "TOTAL_ROWS", "IN_PROCESS", "RTX_SOX_DEFICIENCY", "IN_PROCESS_AND_RTX_SOX"}),
    DateGroups = (data as table, side as text) as table =>
        if not Table.HasColumns(data, "REPORTDATE") then #table({"SIDE", "REPORTDATE", "ROWS"}, {})
        else Table.AddColumn(Table.Group(data, {"REPORTDATE"}, {{"ROWS", each Table.RowCount(_), Int64.Type}}), "SIDE", each side),
    ReportDates = Table.Combine({DateGroups(S[Data], "SOURCE"), DateGroups(T[Data], "SNOWFLAKE")}),

    SourceRows = Table.RowCount(S[Data]), TargetRows = Table.RowCount(T[Data]),
    TypeErrorCount = List.Sum(Table.Column(ColumnProfile, "TYPE_ERRORS")),
    EncodingWarnings = List.Sum(Table.Column(ColumnProfile, "REPLACEMENT_CHARACTER_VALUES")),
    Blocked = SourceRows = 0 or TargetRows = 0 or SchemaIssues > 0 or Table.RowCount(KeyIssues) > 0 or
              TypeErrorCount > 0 or EncodingWarnings > 0 or List.IsEmpty(Common),
    DataResult = if Blocked then "INCOMPLETE - REVIEW EMPTY FILES, SCHEMA, KEYS, TYPES OR ENCODING"
                 else if Table.RowCount(Missing) > 0 or Table.RowCount(Extra) > 0 or Table.RowCount(Differences) > 0 then
                     "DIFFERENCES FOUND"
                 else "BUSINESS CSV VALUES MATCH",
    Overall = if not SameBatchAndScopeConfirmed then "REVIEW FILE PAIR / BATCH / SCOPE"
              else DataResult,
    Summary = #table({"CHECK", "RESULT"}, {
        {"Overall", Overall}, {"Data comparison", DataResult},
        {"Same batch and scope confirmed", SameBatchAndScopeConfirmed},
        {"Source file", SourceFile}, {"Snowflake file", SnowflakeFile},
        {"Checked at UTC", Text.From(DateTimeZone.FixedUtcNow(), "en-US")},
        {"Source data rows", SourceRows}, {"Snowflake data rows", TargetRows},
        {"Expected business columns", List.Count(Expected)}, {"Common columns compared", List.Count(Common)},
        {"Schema issues", SchemaIssues}, {"Key-issue rows (both sides)", Table.RowCount(KeyIssues)},
        {"Unambiguous matched records", Table.RowCount(Pairs)},
        {"Missing in Snowflake (unambiguous keys)", Table.RowCount(Missing)},
        {"Extra in Snowflake (unambiguous keys)", Table.RowCount(Extra)},
        {"Cells compared", Table.RowCount(Cells)},
        {"Cells exactly equal", Table.RowCount(Table.SelectRows(Cells, each [ISSUE] = "EXACT_MATCH"))},
        {"Typed formatting differences", Table.RowCount(Formats)},
        {"Unresolved cell differences", Table.RowCount(Differences)},
        {"Type errors across complete files", TypeErrorCount},
        {"Values containing replacement character", EncodingWarnings},
        {"Metadata excluded from source reconciliation", "INSERT_DATE, UPDATE_DATE, CHECKSUM_VALUE when target-only"},
        {"Null limitation", "Compares parsed CSV values; cannot recover NULL/empty distinctions lost during export."},
        {"CSV structure", "Quoted records checked for consistent field counts before comparison."},
        {"Report value previews", Text.From(PreviewCharacters) & " characters; comparisons use full values. CSV_RECORD includes header as record 1."}
    })
in
    [Summary = Summary, Schema = Schema, KeyIssues = KeyIssues,
     MissingInSnowflake = PresenceReport(Missing), ExtraInSnowflake = PresenceReport(Extra),
     ValueDifferences = Differences, FormattingDifferences = Formats,
     ColumnProfile = ColumnProfile, TypeErrors = TypeErrors,
     BusinessCounts = BusinessCounts, ReportDates = ReportDates]
