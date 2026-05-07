# repowiki-cli

Convert any code repository into a rich, navigable Obsidian wiki — **runs locally, no API keys, no accounts**.

## How it works

```
your repo  →  repowiki-cli  →  Obsidian vault
```

Three phases:
1. **Scan** — maps every file and detects your tech stack (pure filesystem, no AI)
2. **Extract** — compresses source files into structural summaries (AST for Python, regex for 8 other languages) — up to 90% fewer tokens
3. **Generate** — one LLM call per wiki section, in parallel

Output is Obsidian-compatible: `[[WikiLinks]]`, Mermaid diagrams, YAML frontmatter, source-attributed content.

---

## Quickstart

**Step 1 — Install Ollama** (free, runs on your machine):

```
https://ollama.com/download
```

**Step 2 — Pull a model and run:**

```bash
ollama pull gemma4:9b

cd /your/project
python /path/to/repowiki-cli/cli.py
```

repowiki auto-detects the best model you have installed.

---

## Options

```bash
python cli.py                        # auto-detect model, output → .repowiki/
python cli.py --model gemma4:9b      # pick a specific model
python cli.py --output docs/wiki     # custom output directory
python cli.py --lang pt              # Portuguese output (PT-PT)
python cli.py --section "Database"   # regenerate one section only
python cli.py --dry-run              # preview plan without generating
python cli.py --depth shallow        # fastest: ~90% fewer tokens
python cli.py --depth medium         # default: ~73% fewer tokens
python cli.py --depth deep           # full source code (no compression)
python cli.py --update               # only regenerate sections with changed files
python cli.py translate --to pt      # translate an existing wiki to another language
```

---

## Recommended models

| Model | Size | Notes | Install |
|---|---|---|---|
| `gemma4:9b` | ~6 GB | Best balance — recommended | `ollama pull gemma4:9b` |
| `qwen2.5:7b` | ~5 GB | Strong code understanding | `ollama pull qwen2.5:7b` |
| `llama3.1:8b` | ~5 GB | Good general purpose | `ollama pull llama3.1:8b` |
| `gemma4:27b` | ~17 GB | Best quality, needs 16 GB VRAM | `ollama pull gemma4:27b` |

---

## Other AI providers

```bash
python cli.py --provider claude    # needs ANTHROPIC_API_KEY + pip install anthropic
python cli.py --provider openai    # needs OPENAI_API_KEY + pip install openai
```

---

## Open in Obsidian

After generation:

`Obsidian → Settings (⚙) → Open vault → select .repowiki/`

Start at `index.md`.

---

## Output structure

```
.repowiki/
├── index.md                  ← vault entry point
├── Overview/
│   └── Project Overview.md
├── Architecture/
│   ├── System Architecture.md
│   └── Data Flow.md
├── Database/
│   └── Models Reference.md
├── ... (sections adapt to your repo)
└── _meta/
    └── repowiki-metadata.json
```

---

## Requirements

- Python 3.10+ (no pip installs needed for Ollama mode)
- Ollama running: https://ollama.com

---

## License

MIT
