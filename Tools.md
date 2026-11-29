# Tools

Kit 1.1.3 has 31 built-in tools in seven categories. Every tool works on text from the clipboard or the input panel and produces text or a table. Each one is also available from the [CLI](CLI) under its id, and can be used as a step in a [pipeline](Pipelines).

In the tables below, the first column is the name shown in Kit, with the tool id in backticks (the id is what you type in the CLI and in pipeline files). The option names are the labels you see in the full window; in the CLI they are written as flags in camelCase or kebab-case, for example `--sortKeys` or `--sort-keys`. Run `kotilo kit <tool> --help` for the exact flags and defaults of any tool.

## Using options

- In the full window, options sit above the input and output panels. Press `Alt+letter` to change the one that shows that letter.
- In the palette, press `Tab` to show the choice and switch options. Options you type (patterns, secrets, queries) are not shown there; use the full window.
- In the CLI, a bare word picks an option value: `base64 decode` is the same as `base64 --mode decode`.

## Encoding

| Tool | What it does | Options |
|---|---|---|
| Base64 (`base64`) | Encodes or decodes Base64, including files. | Mode (Encode, Decode), URL-safe, Wrap at |
| URL encode (`url`) | Percent-encodes or decodes URLs. | Mode (Encode, Decode), Scope (Component, Full URL), Space as + |
| JWT decode (`jwt`) | Decodes a JWT into Header, Payload, Time claims and Signature. Shows whether it is expired, valid or not valid yet, and verifies HS256, HS384 and HS512 signatures locally. | Secret, Secret encoding (Text, Base64) |
| HTML entities (`html-entity`) | Encodes or decodes HTML entities. | Mode (Encode, Decode), Escape non-ASCII |
| Hex / text / binary (`radix`) | Converts bytes between text (UTF-8), hex, binary, decimal and Base64. | Input (Auto, Text, Hex, Binary, Decimal) |
| Unicode inspector (`unicode`) | Lists each code point with its category and UTF-8 bytes, and flags invisible characters, bidirectional controls, Turkish letters, unpaired surrogates and characters that look like Latin letters. | Normalize (None, NFC, NFD, NFKC, NFKD) |

## Format

| Tool | What it does | Options |
|---|---|---|
| JSON format (`json`) | Formats, minifies, validates and queries JSON. Errors name the line and column. | Mode (Format, Minify), Indent (2 spaces, 4 spaces, Tab), Sort keys, JSONPath |
| JSON ⇄ YAML ⇄ TOML ⇄ XML (`json-convert`) | Converts between the four formats. | From (Auto, JSON, YAML, TOML, XML), To (JSON, YAML, TOML, XML) |
| CSV ⇄ JSON ⇄ Markdown (`csv`) | Converts CSV to JSON or to a Markdown table, and JSON back to CSV. | Mode (CSV → JSON, JSON → CSV, CSV → Markdown), Delimiter (Auto, Comma, Semicolon, Tab, Pipe), First row is header |
| JSON to types (`json-types`) | Generates TypeScript or Kotlin types from JSON. | Language (TypeScript, Kotlin), Root type name, TS style (interface, type) |
| XML format (`xml`) | Formats, minifies, validates and queries XML with XPath. | Mode (Format, Minify), Indent, XPath |
| SQL format (`sql`) | Formats SQL for many dialects. | Dialect (Standard SQL, PostgreSQL, MySQL, MariaDB, SQLite, SQL Server (T-SQL), Oracle PL/SQL, BigQuery, Snowflake, Redshift, ClickHouse, DuckDB, Db2, Hive, Spark SQL, Trino / Presto), Keywords (UPPER, lower, Keep), Indent |

![The CSV tool converting a CSV into a Markdown table.](images/full-csv-markdown.png)

## Text

| Tool | What it does | Options |
|---|---|---|
| Case converter (`case`) | UPPER, lower, Title Case, Sentence case, camelCase, PascalCase, snake_case, kebab-case and CONSTANT_CASE. Turkish-aware. | Case, Language (Auto, Turkish, English) |
| Line tools (`lines`) | Sorts lines A to Z or Z to A, removes duplicates and empty lines, reverses, numbers and trims lines. | Operation (Sort A→Z, Sort Z→A, Remove duplicates, Reverse, Remove empty lines, Number lines, Trim), Ignore case, Natural numbers, Language (Auto, Turkish, English) |
| Text diff (`diff`) | Compares two texts. | Compare with, Granularity (Lines, Words, Characters), Ignore whitespace |
| Regex tester (`regex`) | Tests regular expressions: matches, groups and replacement. | Pattern, Flags, Mode (Match, Replace), Replacement |
| Escape / unescape (`escape`) | Escapes or unescapes strings for JSON, JS, SQL, regex or POSIX shell. | Mode (Escape, Unescape), Language (JSON string, JS string, SQL string, Regex, Shell (POSIX)) |
| Fake data (`fake`) | Generates lorem ipsum, names, emails, addresses, phones, IBANs, company names and UUIDs, with Turkish or English data. | Kind (Lorem ipsum, Name, Email, Address, Phone, IBAN, Company, ID (UUID)), Count, Data locale (Turkish, English) |
| Text counter (`count`) | Counts characters, code points, UTF-16 units, UTF-8 bytes, words, lines, non-empty lines, sentences, paragraphs and whitespace, and estimates reading time. | Language (Auto, Turkish, English) |

Case conversion and sorting use `tr-TR` rules when Turkish is selected, so `İ` and `ı` are handled correctly. With **Language** set to Auto, Kit picks the rules itself; set it to Turkish to force them.

![The Text diff tool showing differences between two texts.](images/full-diff.png)

![The Regex tester showing matches and groups.](images/full-regex.png)

## Time and Number

| Tool | What it does | Options |
|---|---|---|
| Unix timestamp (`timestamp`) | Converts Unix timestamps to dates and back, in any time zone. Shows Unix (s), Unix (ms), ISO 8601 (UTC), Local, Readable, HTTP / RFC 7231 and Relative. | Unit (Auto, Seconds, Milliseconds, Microseconds, Nanoseconds), Time zone |
| Cron expression (`cron`) | Explains a cron expression and lists its next runs. | Time zone, Next runs |
| Duration calculator (`duration`) | Time between two dates, business days (Mon–Fri), a date plus a duration, and unit conversion. | Mode (Between, Add, Convert), Amount |
| Number bases & units (`units`) | Converts between hex, octal, binary and decimal, byte sizes such as KB and MiB, and time units. | Byte units first (SI (1000), IEC (1024)) |

![The Unix timestamp tool showing one value in several formats.](images/full-timestamp.png)

For **Duration calculator** in Between mode, enter two dates, one per line or separated by an arrow. In Add mode, use an amount such as `+3d 4h`, `-2w` or `P1D`.

## Generate and Crypto

| Tool | What it does | Options |
|---|---|---|
| UUID / ULID (`uuid`) | Generates or inspects UUID v4, UUID v7, ULID and NanoID. | Kind (UUID v4, UUID v7, ULID, NanoID), Count, Uppercase |
| Hash (`hash`) | MD5, SHA-1, SHA-256, SHA-384, SHA-512, CRC32 and HMAC. | Algorithm (All, MD5, SHA-1, SHA-256, SHA-384, SHA-512, CRC32), HMAC key, Output (Hex, Base64), Uppercase |
| Password generator (`password`) | Generates random passwords or passphrases and shows their strength (Weak, Fair, Strong, Very strong). | Kind (Random, Passphrase), Length, Count, Lowercase, Uppercase, Digits, Symbols, Exclude ambiguous, Words, Separator |

HMAC is not defined for CRC32; choosing both produces the error "HMAC is not defined for CRC32".

![The Hash tool with all algorithms listed.](images/full-hash.png)

## Web and Network

| Tool | What it does | Options |
|---|---|---|
| URL parser (`url-parse`) | Splits a URL into Scheme, Username, Password, Host, Port, Path, Query, Fragment and Origin. | Decode values |
| Query string (`query`) | Converts a URL query string to JSON and back. | Direction (Query → JSON, JSON → Query), Bracket nesting (a[b]=1) |
| HTTP status & MIME (`http-ref`) | Looks up HTTP status codes and MIME types. | Table (Status codes, MIME types) |

## Color and Visual

| Tool | What it does | Options |
|---|---|---|
| Color converter (`color`) | Converts between HEX, RGB, HSL and OKLCH, and checks WCAG contrast. | Contrast against |
| Theme palette (`theme-palette`) | Copies the color codes of the seven dev themes. | Format (Table, CSS, JSON, TOML), Color (HEX, RGB, HSL) |

## Pipelines as tools

Saved [pipelines](Pipelines) appear in the sidebar's **PIPELINES** section and in the palette like tools, and plugins appear in their categories. The status bar counts all three: "tools · pipelines · plugins".

## Clipboard detection

When detection is on, Kit asks every tool how well it fits the clipboard. Examples of what is recognized: a JWT (three dot-separated Base64url parts), JSON, a Unix timestamp (10 or 13 digits), a URL, Base64, hex, a cron expression, a UUID, an ISO date and CSV. The palette shows the best three. The names Kit shows in the strip ("JWT", "JSON", "a timestamp", "a cron expression", "a UUID", "a URL", "a color", "HTML entities", "Binary bytes", "Hidden characters", "XML", "SQL", "ISO 8601 duration", "Number or size", "query string", "HTTP status code") come from the tool that matched. See [Settings](Settings#clipboard-detection).

## Related pages

- [Palette](Palette)
- [Full Window](Full-Window)
- [CLI](CLI)
- [Plugins](Plugins): add your own tools.
