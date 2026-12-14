# chessmind

A local chess-focused chat assistant that pairs a local LLM (via Ollama) with a chess engine (Stockfish / Maia). The LLM handles conversation; the engine does the calculations. Answers are grounded in engine output, not invented numbers.

> Docs: [App Overview](docs/architecture/overview.md) · [Local Model Feasibility](docs/research/local-model-feasibility.md) · [Engine I/O](docs/design/engine-io.md) · [Analysis Pipeline](docs/design/analysis-pipeline.md) · [Prompts](prompts/README.md)  
> Languages: [English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md)

## Why this exists

General LLMs cannot reliably “see” a chess board. They may hallucinate evaluations or best moves from a FEN. Engines are strong but cannot talk. chessmind splits roles:

- **Engine (Stockfish / Maia)**: evaluation, best move, PV, tactics
- **LLM**: intent parsing, explanation, follow-up questions
- **Glue (this app)**: runs engines from structured requests, feeds results back to the LLM, and verifies numbers

## How it works (high level)

1. User sends a message (optionally PGN/FEN or a question like “was NxF7 a mistake?”).
2. Code routes deterministically when clear (PGN-only text → full game review). Otherwise a small **router** model picks the target ply/move comparison with JSON enforced.
3. Backend runs the engine on the right position(s) and builds a **normalized report**.
4. A **narrator** model turns the report into text; outputs are checked against the report (numeric/SAN verification).

## Project status

**Investigation / design phase.** No full app yet. Current focus: validate local model JSON routing, prototype UCI integration, define report schema and narration checks.

## Recommended models

Based on public CPU-focused benchmarks (tool/JSON routing) and RAM/latency tradeoffs. Real speed depends on CPU, quantization, and whether “thinking” is enabled.

### A) This machine (tested profile: Ryzen 3 7320U, 15 GB RAM, Radeon 610M, CPU inference)

| Use in app | Model (Ollama tag) | Approx download (Q4) | Notes |
| --- | --- | --- | --- |
| **Router (slot extraction)** | `qwen3:0.6b` | ~0.4 GB | Good balance for this class; turn thinking **off**. |
| **Narrator / game review** | `qwen3:1.7b` | ~1.1 GB | Strongest small model in many routing benchmarks, but expect **~20–30 s** per long answer on this CPU in practice. Turn thinking **off**. |
| **Faster narrator alternative** | `lfm2.5:1.2b` | ~0.7 GB | Much faster; can be fine if prompts are strict and you validate numbers. |
| **Fallback** | — | — | No LLM: slash commands + engine/templates. App still works. |

Avoid `qwen3:4b`+ for interactive chat on this machine (latency is typically impractical). Aggressive quantization can hurt tool/JSON reliability for Qwen3-class models; prefer standard Ollama Q4 and test with `prompts/test-set.md`.

```bash
ollama pull qwen3:0.6b
ollama pull qwen3:1.7b
# optional
ollama pull lfm2.5:1.2b
```

### B) Stronger PC (guidance)

“Stronger”: modern 6–8+ core CPU with good single-thread, **16–32 GB RAM**, or a discrete NVIDIA GPU (CUDA) makes larger instruct models more comfortable.

| Tier | Examples (Ollama) | Notes |
| --- | --- | --- |
| Light (8–16 GB RAM, CPU/small GPU) | `qwen2.5:3b-instruct`, `phi4-mini`, `gemma3:4b` | Better narration than 1.7B if latency is acceptable |
| Mid (16–32 GB RAM or 6–8 GB VRAM) | `qwen2.5:7b-instruct`, `qwen3:8b` (if available) | Better explanations; still verify JSON routing |
| Higher quality (GPU recommended) | Larger instruct models with good JSON discipline | Engine remains the source of truth for chess facts |

**Rules:** enforce JSON schema for routing when possible; narration quality beats benchmark scores if numbers are validated; never trust the LLM for evaluations.

## Vision / board images

Small VLMs are unreliable for extracting accurate FEN from photos/screenshots (one wrong piece can break analysis). Prefer pasting **FEN/PGN**. See [vision-input](docs/research/vision-input.md).

## Documentation

- [App Overview](docs/architecture/overview.md)
- [Local Model Feasibility](docs/research/local-model-feasibility.md)
- [Vision Input Notes](docs/research/vision-input.md)
- [Analysis Pipeline](docs/design/analysis-pipeline.md)
- [Engine I/O (UCI)](docs/design/engine-io.md)
- [Prompts](prompts/README.md)

## Engines

Always download the **latest stable release** of Stockfish (and lc0/Maia weights if you use them) at install time from official sources. Do not pin to old binaries unless you have a specific reason; newer stable builds usually include bug fixes and strength improvements.

## License

MIT. Engines and model weights have their own licenses (e.g. Stockfish is GPLv3).
