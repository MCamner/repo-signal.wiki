# Architecture

Main structure:

```text
repo-signal/
├── repo_signal/
│   ├── cli.py                   # CLI entrypoint
│   ├── analyze.py               # repo scanner and report generator
│   ├── doctor.py                # health checks
│   ├── readme_score.py          # README quality scoring
│   ├── ask.py                   # AI ask pipeline
│   ├── skill.py                 # skill creation
│   ├── export_codex.py          # codex/context exporter
│   ├── semantic.py              # semantic analysis
│   ├── ai/
│   │   ├── providers/           # Anthropic + OpenAI providers
│   │   └── prompts/             # prompt templates
│   ├── core/
│   │   ├── models.py            # data models
│   │   └── scanner.py           # file scanner
│   ├── pipeline/                # ask pipeline (context, prompts, response)
│   ├── repoaware/               # repo-aware context building and ranking
│   ├── symbols/                 # symbol extraction and summarization
│   ├── graph/                   # repo graph builder
│   └── vectorstore/             # Chroma + OpenAI vector stores
├── skills/                      # built-in skill definitions
├── tools/                       # build and routing utilities
├── bin/                         # bin wrapper
├── tests/
├── docs/
├── examples/                    # sample report outputs
├── README.md
├── CHANGELOG.md
├── VERSION
└── pyproject.toml
```

Design principle:

> Local first. Safe by default. Explain before patching.
