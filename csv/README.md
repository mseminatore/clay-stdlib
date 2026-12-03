# stdlib/csv

CSV parsing and generation for Clay, following RFC 4180.

## Usage

```clay
import("stdlib/csv")
```

## Parsing

```clay
// Parse to an Array of Arrays of Strings
rows = Csv parse("name,age\nAlice,30\nBob,25")
rows at(0)           // ["name", "age"]
rows at(1)           // ["Alice", "30"]

// Quoted fields may hold separators, quotes ("") and line breaks
Csv parse("\"Smith, J\",\"said \"\"hi\"\"\"")   // [["Smith, J", "said \"hi\""]]

// Parse with headers: an Array of Dicts
records = Csv parseWithHeader("name,age\nAlice,30\nBob,25")
records at(0) get("name")   // "Alice"
records at(1) get("age")    // "25"

// Another separator
Csv parse("a;b\n1;2", #{sep: ";"})   // [["a", "b"], ["1", "2"]]
```

Lines may end with `\n`, `\r\n` or `\r`; blank lines are skipped. Values are Strings: convert
them yourself, or use the dataframe brick, which infers column types. In `parseWithHeader`, a
line with fewer fields than the header gives `nil` for the missing ones.

## Generation

```clay
Csv stringify([["name", "age"], ["Alice", 30], ["Bob", nil]])
// "name,age\nAlice,30\nBob,"

Csv stringifyWithHeader([#{name: "Alice", age: 30}, #{name: "Bob"}])
// "name,age\nAlice,30\nBob,"
```

`nil` is written as an empty field, other values with `toString`, and a field holding the
separator, a quote or a line break is quoted. Lines are joined with `\n` (no final line break).

## Methods

| Method | Description |
|--------|-------------|
| `parse(str, opts)` | CSV text to an Array of rows (Arrays of Strings) |
| `parseWithHeader(str, opts)` | CSV text to an Array of Dicts (first line = keys) |
| `stringify(rows, opts)` | An Array of rows to CSV text |
| `stringifyWithHeader(records, names, opts)` | An Array of Dicts to CSV text with a header line (`names`: the columns, default every key) |

`opts` is an optional Dict; `sep` sets the separator (one character, default `,`).
