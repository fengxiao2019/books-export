# books-export

Export Apple Books annotations (highlights, notes, looked-up words) to Anki CSV, Markdown, JSON, or full CSV.

Apple Books stores all your highlights and notes in a local SQLite database on macOS, but provides no built-in export. This tool reads that database and gives you your annotations in whatever format you need.

## Quick start

```bash
# Export all annotations as Anki-ready CSV
./books-export --format anki > anki_import.csv

# Export only annotations since a date (incremental sync)
./books-export --format anki --since 2026-06-01 > new.csv

# Export as Markdown, grouped by book
./books-export --format md > highlights.md

# Export full data as CSV
./books-export --format csv > all.csv

# Export as JSON
./books-export --format json > all.json
```

## Formats

| Flag | Output | Use case |
|---|---|---|
| `--format anki` | Two-column CSV: `front,back` | Import directly into Anki. Front = highlighted text, Back = book citation |
| `--format csv` | Full CSV with all fields | Spreadsheet analysis, custom processing |
| `--format md` | Markdown grouped by book | Readable review, paste into notes |
| `--format json` | JSON array | Feed into other tools or scripts |

## How it works

On macOS, Apple Books stores annotations in:

```
~/Library/Containers/com.apple.iBooksX/Data/Documents/
├── AEAnnotation/AEAnnotation_v10312011_1727_local.sqlite   ← annotations
└── BKLibrary/BKLibrary-1-091020131601.sqlite                ← book metadata
```

`books-export` joins these two databases and outputs your data. It never writes to them — read-only, safe.

## Requirements

- macOS with Apple Books
- Python 3.7+
- No external dependencies (stdlib only)

## Install

```bash
git clone https://github.com/fengxiao2019/books-export.git
chmod +x books-export/books-export
# optional: symlink to PATH
ln -s $(pwd)/books-export/books-export /usr/local/bin/books-export
```

## Companion workflow

If you use **Kindle** alongside Apple Books:

| Source | Path |
|---|---|
| Kindle | USB → export Vocabulary Builder → CSV → Anki |
| Books | `books-export --format anki` → CSV → Anki |

Both feed into the same Anki deck for unified review.

## License

MIT
