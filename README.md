# books-export

多源阅读标注导出工具 — 支持 **Apple Books**、**Kindle My Clippings**、**Kindle 生词本** → Anki CSV / Markdown / JSON / CSV。

## Quick start

```bash
# Apple Books 标注（默认）
books-export --format anki > anki.csv

# Kindle 高亮（USB 连接后自动检测 /Volumes/Kindle）
books-export --source kindle --format anki > kindle.csv

# Kindle 生词本
books-export --source kindle-vocab --format anki > vocab.csv

# 增量导出（只导出某日期之后）
books-export --source books --since 2026-06-01 --format md

# Markdown 按书分组
books-export --source kindle --format md > highlights.md
```

## Sources

| `--source` | 数据来源 | 设备要求 |
|---|---|---|
| `books`（默认） | Apple Books 高亮、笔记 | macOS |
| `kindle` | Kindle My Clippings.txt 高亮、笔记 | Kindle USB 连接 |
| `kindle-vocab` | Kindle 生词本（Vocabulary Builder） | Kindle USB 连接 |

## Formats

| `--format` | 输出 | 用途 |
|---|---|---|
| `anki` | 双列 CSV：`正面,背面` | 直接导入 Anki |
| `csv` | 完整字段 CSV | 表格分析 |
| `md` | Markdown 按书分组 | 可读回顾 |
| `json` | JSON 数组 | 其他工具消费 |

## How it works

### Apple Books (`--source books`)

读取 macOS 本地 SQLite 数据库：

```
~/Library/Containers/com.apple.iBooksX/Data/Documents/
├── AEAnnotation/AEAnnotation_*.sqlite   ← 标注
└── BKLibrary/BKLibrary_*.sqlite         ← 书名/作者
```

### Kindle (`--source kindle` / `--source kindle-vocab`)

读取 Kindle USB 挂载上的文件：

```
/Volumes/Kindle/
├── documents/My Clippings.txt           ← 高亮/笔记
└── system/vocabulary/vocab.db           ← 生词本
```

Kindle 路径自动检测，也可用 `--kindle-path` 指定。

## Requirements

- macOS（Apple Books 来源）或任意系统（Kindle 来源）
- Python 3.7+
- 零外部依赖（仅标准库）

## Install

```bash
git clone https://github.com/fengxiao2019/books-export.git
chmod +x books-export/books-export
ln -s $(pwd)/books-export/books-export ~/.local/bin/books-export
```

## Unified workflow

```
┌──────────────┐     ┌───────────────┐     ┌─────────────────┐
│  Apple Books  │     │  Kindle       │     │  Kindle          │
│  标注/划线    │     │  My Clippings │     │  Vocabulary      │
└──────┬───────┘     └───────┬───────┘     └────────┬────────┘
       │ --source books      │ --source kindle      │ --source kindle-vocab
       ▼                     ▼                      ▼
   ┌─────────────────────────────────────────────────────┐
   │                  Anki 统一牌组                        │
   │           (单词 + 句子 + 高亮 + 出处)                 │
   └─────────────────────────────────────────────────────┘
```

## License

MIT
