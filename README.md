## Ian Murphy

Infrastructure and operations engineer in the Bay Area. I build local-first AI tooling: agent workflows with a human approval step, retrieval over personal notes, and guardrails that keep model output honest.

Most of my work is in private repos, which is why the contribution graph is busier than what's public. lancedb-vault-rag is extracted from a larger private RAG project, so its public history is short; grounded-tailor is a small new project.

### Selected work

| Project | What it is |
|---|---|
| [grounded-tailor](https://github.com/ianmxaof/grounded-tailor) | LangGraph agent that tailors resume bullets to a job. A deterministic guard blocks invented numbers and unsupported skill claims; a human-review interrupt gates the output. |
| [lancedb-vault-rag](https://github.com/ianmxaof/lancedb-vault-rag) | Hybrid RAG over a Markdown/Obsidian vault: LanceDB vectors plus full-text search, RRF fusion, cross-encoder rerank, and a benchmark with pass/fail gates. |
| [openclaw-orchestration](https://github.com/ianmxaof/openclaw-orchestration) | FastAPI host for YAML-defined agent workflows with human gates and swappable agents. |
| [maltbot-skill-decide-inbox](https://github.com/ianmxaof/maltbot-skill-decide-inbox) | Next.js dashboard that queues everything background agents propose into one approve / ignore / escalate inbox. |
| [prompt-library](https://github.com/ianmxaof/prompt-library) | Local-first Tauri desktop app for AI prompts: auto-classification, use-case folders, and intent-first recall search. |

### Working style

Small, testable pieces; evaluations with explicit gates; local models where they are good enough; a person in the loop where mistakes are expensive.

**Stack:** Python, TypeScript, LangGraph, FastAPI, Next.js, Tauri, LanceDB, Ollama.
