# wcm_shared_results

Shared WRF model-run evaluation on ETH Euler: notebooks for analysis and
plots, plus a small Python package (`wcm_eval`) of reusable helpers.

## Quickstart

Requires [uv](https://docs.astral.sh/uv/). First-time setup:

```bash
uv sync
uv run python -m ipykernel install --user \
  --name wcm-eval --display-name "WCM eval (uv)"
export WCM_WRF_DATA=/cluster/scratch/$USER/wrf   # your WRF output root
```

Then open a notebook in JupyterLab / JupyterHub / VS Code and pick the
**WCM eval (uv)** kernel. Start new notebooks by copying
`notebooks/template.ipynb`.

## AI coding agents

This repo uses [`AGENTS.md`](AGENTS.md) as the single source of truth for AI
coding agents. Tool-specific files (`CLAUDE.md`, `.cursorrules`,
`.github/copilot-instructions.md`, `.clinerules`, `GEMINI.md`, `.rules`) are
one-line stubs pointing at it. **Edit `AGENTS.md` to change the rules for
everyone.**
