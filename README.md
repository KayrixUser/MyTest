let
    // Edit these two paths in Excel. Use complete production CSV exports with headers.
    SqlFile = "C:\Exports\SQL AuthorizationPackage.csv",
    SnowflakeFile = "C:\Exports\Snowflake AuthorizationPackage.csv",
    SqlDelimiter = ",",
    SnowflakeDelimiter = ",",
    SqlEncoding = 65001,
    SnowflakeEncoding = 65001,

    // Parse CSV records before comparing values. Quoted commas and line breaks stay in the field.
    ReadCsv = (path as text, source as text, delimiter as text, defaultEncoding as number) as table =>
        let
            bytes = Binary.Buffer(File.Contents(path)),
            prefix = Binary.ToText(Binary.Range(bytes, 0, List.Min({3, Binary.Length(bytes)})), BinaryEncoding.Hex),
            bom = if Text.StartsWith(prefix, "EFBBBF", Comparer.OrdinalIgnoreCase) then {3, 65001}
                else if Text.StartsWith(prefix, "FFFE", Comparer.OrdinalIgnoreCase) then {2, 1200}
                else if Text.StartsWith(prefix, "FEFF", Comparer.OrdinalIgnoreCase) then {2, 1201}
                else {0, defaultEncoding},
            payload = Binary.Buffer(Binary.Range(bytes, bom{0})),
            decoded = Text.FromBinary(payload, bom{1}),
            checked = if Text.ToBinary(decoded, bom{1}, false) = payload then payload
                else error (source & ": the selected encoding changes the file bytes. Check the export encoding."),
            lines = Lines.FromBinary(checked, [
                QuoteStyle = QuoteStyle.Csv, CsvStyle = CsvStyle.QuoteAfterDelimiter,
                Delimiter = delimiter, Encoding = bom{1}]),
            // Ignore trailing empty lines. A record made up of delimiters is still a data row.
            records = List.Buffer(List.RemoveLastN(lines, each _ = "")),
            split = Splitter.SplitTextByDelimiter(delimiter, QuoteStyle.Csv, CsvStyle.QuoteAfterDelimiter),
            headers = if List.IsEmpty(records) then error (source & ": empty file.")
                else List.Transform(split(records{0}), each Text.Upper(Text.Trim(_), "en-US")),
            width = List.Count(headers),
            names = if width < 2 or List.Contains(headers, "") or List.Count(List.Distinct(headers)) <> width
                then error (source & ": check delimiter, encoding and header row. Headers must be nonblank and unique.")
                else headers,
            data = List.Buffer(List.Skip(records)),
            rows = List.Transform(List.Positions(data), (i) =>
                let cells = split(data{i})
                in if List.Count(cells) = width then cells
                   else error (source & ": CSV record " & Text.From(i + 2) & " has " &
                       Text.From(List.Count(cells)) & " fields; header has " & Text.From(width) & ".")),
            parsed = Table.FromRows(rows, names)
        in
            Table.Buffer(parsed),

    // The 68 required fields come from the production field map. Role suffixes follow one rule.
    PackageFields = {
        "CONTENT_ID", "LAST_UPDATED", "SAP_ID", "AUTHORIZATION_PACKAGE_NAME", "ACRONYM",
        "OPERATIONAL_STATUS", "INFORMATION_CLASSIFICATION", "ATOIATO_DATE", "ATOIATO_EXPIRATION_DATE",
        "CONNECTIVITY", "PACKAGE_ACRONYM", "_COMPLIANT", "HRC_RELATED_PACKAGE_ACRONYMS",
        "SAP_ID_RTN", "COUNT_OF_CONTROLS_WITH_OPEN_POAMS", "ENTITY", "BUSINESS", "CONFIRMEDINARCHER",
        "COUNT_OF_CONTROLS", "BASELINE_RECOMMENDATION", "CONTROL_SET_VERSION_NUMBER", "STUB_ENTRY_RTN",
        "SAP_INACTIVE", "IN_CONTINUOUS_MONITORING", "AUTHORIZATION_PACKAGE_SOURCE", "FIRST_PUBLISHED"
    },
    RoleFields = {
        "INFORMATION_OWNER_IO", "INFORMATION_SYSTEM_OWNER_ISO", "SENIOR_INFORMATION_SYSTEMS_SECURITY_OFFICER_SISSO",
        "AUTHORIZING_OFFICIAL_AO", "INFORMATION_SYSTEM_SECURITY_OFFICER_ISSO", "SECURITY_CONTROL_ASSESSOR_SCA",
        "AUTHORIZING_OFFICIAL_DESIGNATED_REPRESENTATIVE_AODR", "ADDITIONAL_VISIBILITY",
        "ALTERNATE_INFORMATION_SYSTEM_OWNER_ISO", "ALTERNATE_SECURITY_CONTROL_ASSESSOR_SCA",
        "ALTERNATE_INFORMATION_SYSTEM_SECURITY_OFFICER_ISSO", "ALTERNATE_SYSTEM_ADMINISTRATOR_SA",
        "INFORMATION_SYSTEM_SECURITY_MANAGER_ISSM", "SYSTEM_ADMINISTRATOR_SA"
    },
    Prefix = "ARCHER_CONTENT_AUTHORIZATION_PACKAGE_",
    Aliases = [CONTENT_ID = Prefix & "CONTENT_ID", LAST_UPDATED = Prefix & "LAST_UPDATED",
        FIRST_PUBLISHED = Prefix & "FIRST_PUBLISHED", CONFIRMEDINARCHER = Prefix & "CONFIRMED_IN_ARCHER",
        _COMPLIANT = "PCT_COMPLIANT", BUSINESS = "BUSINESS_NAME", ENTITY = "ENTITY_NAME"],
    Map = List.Buffer(List.Transform(PackageFields, (f) => [Sql = f, Sf = Record.FieldOrDefault(Aliases, f, f)]) &
        List.Combine(List.Transform(RoleFields, (f) => {
            [Sql = f, Sf = f], [Sql = f & "_NAME", Sf = f & "_NAME_ONLY"], [Sql = f & "_UID", Sf = f & "_ID_ONLY"]}))),

    Sql = ReadCsv(SqlFile, "SQL Server", SqlDelimiter, SqlEncoding),
    Sf = ReadCsv(SnowflakeFile, "Snowflake", SnowflakeDelimiter, SnowflakeEncoding),
    SqlHeaders = List.Buffer(Table.ColumnNames(Sql)),
    SfHeaders = List.Buffer(Table.ColumnNames(Sf)),
    SfKey = Aliases[CONTENT_ID],

    // Classification never changes the raw value shown or used for field equality.
    CellKind = (v as nullable text) as text =>
        if v = null or v = "" then "Empty CSV cell"
        else if Text.Trim(v) = "" then "Whitespace only"
        else if List.Contains({"NULL", "\N"}, Text.Upper(Text.Trim(v), "en-US")) then "Null-like text"
        else "Text",
    Groups = (t as table, id as text, tag as text) as table =>
        let
            keyed = if not Table.HasColumns(t, id) then error (tag & ": required join header is missing: " & id)
                else Table.SelectRows(t, each CellKind(Record.Field(_, id)) = "Text"),
            grouped = Table.Group(keyed, {id}, {
                {tag & "Count", each Table.RowCount(_), Int64.Type},
                {tag & "Row", each if Table.RowCount(_) = 1 then _{0} else null, type nullable record}})
        in
            Table.RenameColumns(grouped, {{id, tag & "Key"}}),
    Joined = Table.Buffer(Table.Join(Groups(Sql, "CONTENT_ID", "SQL"), {"SQLKey"},
        Groups(Sf, SfKey, "SF"), {"SFKey"}, JoinKind.FullOuter)),
    Keys = List.Buffer(Table.ToRecords(Joined)),
    Pairs = List.Buffer(List.Select(Keys, each [SQLCount] = 1 and [SFCount] = 1)),
    Paired = List.Count(Pairs),
    Available = List.Buffer(List.Select(Map, each List.Contains(SqlHeaders, [Sql]) and List.Contains(SfHeaders, [Sf]))),

    // One result table. SQL_Count and Snowflake_Count always refer to the Result on that row.
    OutputType = type table [Section = text, Field = nullable text, Result = text, Content_ID = nullable text,
        SQL_Value = nullable text, Snowflake_Value = nullable text, SQL_Count = nullable number,
        Snowflake_Count = nullable number, Compared_IDs = nullable number, Differences = nullable number],
    CountRow = (sectionName as text, field as nullable text, result as text, left as nullable number, right as nullable number) as list =>
        {sectionName, field, result, null, null, null, left, right, null, null},
    Summaries = {
        CountRow("Summary", null, "Export rows", Table.RowCount(Sql), Table.RowCount(Sf)),
        CountRow("Summary", null, "Required headers found (of " & Text.From(List.Count(Map)) & ")",
            List.Count(List.Select(Map, each List.Contains(SqlHeaders, [Sql]))),
            List.Count(List.Select(Map, each List.Contains(SfHeaders, [Sf])))),
        CountRow("Summary", "CONTENT_ID", "IDs appearing in only one export",
            List.Count(List.Select(Keys, each [SFCount] = null)), List.Count(List.Select(Keys, each [SQLCount] = null))),
        {"Summary", "CONTENT_ID", "Unique shared IDs used for value comparisons", null, null, null, null, null, Paired, null}},
    SchemaRows = List.Transform(List.Select(Map, each not List.Contains(SqlHeaders, [Sql]) or not List.Contains(SfHeaders, [Sf])),
        (f) => {"Schema", f[Sql], "Required header missing", null,
            if List.Contains(SqlHeaders, f[Sql]) then f[Sql] else "(missing) " & f[Sql],
            if List.Contains(SfHeaders, f[Sf]) then f[Sf] else "(missing) " & f[Sf], null, null, null, null}),
    KeyStats = (t as table, name as text) as record =>
        if not Table.HasColumns(t, name) then [Missing = null, Repeats = null] else
        let
            ids = List.Buffer(Table.Column(t, name)),
            usable = List.Buffer(List.Select(ids, each CellKind(_) = "Text"))
        in [Missing = List.Count(ids) - List.Count(usable), Repeats = List.Count(usable) - List.Count(List.Distinct(usable))],
    KeyCounts = List.Combine(List.Transform({"CONTENT_ID", "SAP_ID", "SAP_ID_RTN"}, (id) =>
        let s = KeyStats(Sql, id), f = KeyStats(Sf, if id = "CONTENT_ID" then SfKey else id)
        in {CountRow("Keys", id, "Empty, whitespace or null-like ID rows", s[Missing], f[Missing]),
            CountRow("Keys", id, "Extra duplicate rows for populated IDs", s[Repeats], f[Repeats])})),
    KeyIssues = List.Transform(List.Select(Keys, each [SQLCount] <> 1 or [SFCount] <> 1), (k) =>
        {"ID detail", "CONTENT_ID",
            Text.Combine(List.RemoveNulls({if k[SFCount] = null then "SQL only" else null,
                if k[SQLCount] = null then "Snowflake only" else null,
                if k[SQLCount] <> null and k[SQLCount] > 1 then "Duplicate SQL ID" else null,
                if k[SFCount] <> null and k[SFCount] > 1 then "Duplicate Snowflake ID" else null}), " / "),
            if k[SQLKey] <> null then k[SQLKey] else k[SFKey], null, null,
            if k[SQLCount] = null then 0 else k[SQLCount], if k[SFCount] = null then 0 else k[SFCount], null, null}),

    CompareField = (f as record) as record =>
        let
            sqlKinds = List.Buffer(List.Transform(Table.Column(Sql, f[Sql]), CellKind)),
            sfKinds = List.Buffer(List.Transform(Table.Column(Sf, f[Sf]), CellKind)),
            profile = List.Transform({"Empty CSV cell", "Whitespace only", "Null-like text"}, (kind) =>
                CountRow("Field population", f[Sql], kind, List.Count(List.Select(sqlKinds, each _ = kind)),
                    List.Count(List.Select(sfKinds, each _ = kind)))),
            diffs = List.Buffer(List.RemoveNulls(List.Transform(Pairs, (p) =>
                let l = Record.Field(p[SQLRow], f[Sql]), r = Record.Field(p[SFRow], f[Sf])
                in if l = r then null else
                    {"Value difference", f[Sql], "SQL: " & CellKind(l) & " / SF: " & CellKind(r),
                        p[SQLKey], l, r, null, null, null, null}))),
            summary = {"Field summary", f[Sql], if Paired = 0 then "No comparable IDs" else "Exact exported text",
                null, null, null, null, null, Paired, List.Count(diffs)}
        in [Summary = summary, Population = profile, Details = diffs],
    Fields = List.Buffer(List.Transform(Available, CompareField)),
    AllDifferences = List.Buffer(List.Combine(List.Transform(Fields, each [Details]))),
    ChangedIDs = List.Count(List.Distinct(List.Transform(AllDifferences, each _{3}))),
    Totals = {
        {"Summary", null, "Shared IDs with an exact-text difference in comparable fields",
            null, null, null, null, null, Paired, ChangedIDs},
        {"Summary", null, "Differing field values on unique shared IDs",
            null, null, null, null, null, Paired, List.Count(AllDifferences)}},
    ResultRows = List.Combine({Summaries, Totals, SchemaRows, KeyCounts, List.Transform(Fields, each [Summary]),
        List.Combine(List.Transform(Fields, each [Population])), KeyIssues, AllDifferences})
in
    Table.FromRows(ResultRows, OutputType)
