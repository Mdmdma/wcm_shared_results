# AGENTS.md

Single source of truth for AI coding agents working in this repo. Tool-specific
files (`CLAUDE.md`, `.cursorrules`, `.github/copilot-instructions.md`, …) are
stubs that point here. **Edit this file to change the rules for everyone.**

## Project

`wcm_shared_results` is a small shared repo for WRF model-run evaluation on the
ETH Euler cluster. It holds notebooks for analysis and plotting, plus a small
Python package (`wcm_eval`) of reusable helpers.

- **Notebooks** do all plot generation. No display is available on the login
  node; plots render inline in Jupyter (local, JupyterHub, or VS Code).
- **`wcm_eval/`** holds reusable Python code: I/O, plotting helpers,
  diagnostics. Anything used by two or more notebooks belongs here.
- **Results repo.** Notebooks are committed **with their rendered outputs** so
  anyone (including GitHub's viewer) can read results without re-running.

## Environment

This project uses **[uv](https://docs.astral.sh/uv/)**. Do not use `pip`,
`conda`, `venv`, or `poetry` directly.

### First-time setup

```bash
uv sync
uv run python -m ipykernel install --user \
  --name wcm-eval --display-name "WCM eval (uv)"
```

That creates `.venv/`, installs all runtime + dev dependencies, installs the
`wcm_eval` package in editable mode, and registers a Jupyter kernel. In any
Jupyter UI (JupyterLab, JupyterHub, VS Code) pick the **WCM eval (uv)** kernel.

### Daily use

```bash
uv sync                    # after pulling, to match the lockfile
uv run <command>           # runs a command inside the env
uv add <pkg>               # adds a runtime dep + updates uv.lock
uv add --group dev <pkg>   # adds a dev-only dep
uv run ruff check .        # lint
uv run ruff format .       # format
```

Always commit `uv.lock` alongside `pyproject.toml` changes.

### Optional: faster imports via scratch

Euler's `$HOME` is a network filesystem. If cold-cache notebook startup ever
hurts, put the venv on scratch:

```bash
export UV_PROJECT_ENVIRONMENT=/cluster/scratch/$USER/venvs/wcm-eval
uv sync
```

Caveat: `/cluster/scratch/$USER` auto-purges after ~2 weeks of inactivity, so
the env will occasionally disappear and need a fresh `uv sync`. Only do this
if the default `.venv` is actually slow.

### `wrf-python` caveat

`wrf-python` needs NetCDF/HDF5 Fortran bindings and has historically been hard
to build from source. If `uv sync` fails on it:

1. `module load netcdf hdf5` then retry `uv sync`.
2. If it still fails, remove `wrf-python` from `pyproject.toml` and destagger /
   derive variables manually with `xarray` / `numpy`. Leave a note at the top
   of the removed section so the next person knows why.

## Cluster etiquette (Euler)

This repo's working directory lives on an **Euler login node**. Login-node
rules (<https://scicomp.ethz.ch/wiki/Login_Nodes>):

- **No heavy computation on the login node.** Hard cap is ~60 CPU-minutes per
  process. Anything longer or memory-heavy must go through SLURM.
- **Submit batch jobs with `sbatch`; use `srun` for short interactive work.**
  Always pass explicit `--time`, `--mem-per-cpu` (or `--mem`),
  `--cpus-per-task`, and `--gpus` if needed. No relying on defaults.

Example (short interactive session):

```bash
srun --time=01:00:00 --mem-per-cpu=4G --cpus-per-task=2 --pty bash
```

Jupyter/notebook work for evaluation is small and normally fits on the login
node, but if a cell runs more than a few minutes, move it to a batch job.

## Data & outputs

- **Raw WRF data** lives on scratch or group storage, **not** in this repo.
  Notebooks and helpers read the root path from the `WCM_WRF_DATA` env var:

  ```bash
  export WCM_WRF_DATA=/cluster/scratch/$USER/wrf
  ```

  Treat raw WRF files as read-only.

- **Intermediate artifacts** (preprocessed NetCDFs, large caches) go under
  `/cluster/scratch/$USER/wcm/` or similar. Never into `$HOME`, never into the
  repo.

- **Small figures** (< 1 MB) may be committed under `figures/` if they're
  worth linking from slides or PRs. Plots inside notebooks already get
  committed with the notebook outputs, so a separate PNG is usually
  redundant — only export when you need a standalone file.

- **Never commit NetCDF, HDF5, GRIB, or similar large binaries.** `.gitignore`
  already blocks them; don't `-f` around it.

## Notebooks

- **All plot generation lives in notebooks.** Keep code in notebooks thin —
  import from `wcm_eval`, call helpers, visualize.
- Start a new notebook from `notebooks/template.ipynb`.
- Name notebooks `NN_topic.ipynb` (e.g., `01_overview.ipynb`,
  `02_precip_bias.ipynb`). The numeric prefix gives the folder a reading
  order.
- **First cell (markdown):** metadata — run ID, date range, author, date, a
  one-sentence abstract.
- **Second cell (code):** autoreload + imports (see template).
- **Commit notebooks with outputs.** Before committing, `Restart Kernel & Run
  All` so the stored outputs match the code. Stale outputs are worse than no
  outputs.

## Shared helpers (`wcm_eval`)

- If code is used by two or more notebooks, move it into a module under
  `wcm_eval/` and `from wcm_eval.<mod> import ...` in the notebook.
- Keep modules small and focused (e.g., `io.py`, `plotting.py`,
  `diagnostics.py`).
- With autoreload on, edits to `.py` files take effect in running notebooks
  without a kernel restart.

## Code conventions

- **I/O:** prefer `xarray` over raw `netCDF4`. Open WRF files with
  `xr.open_dataset` (and `xr.open_mfdataset` for multi-file runs).
- **Projections:** default map projection is `cartopy.crs.LambertConformal`
  matching the WRF grid, unless a diagnostic really needs something else.
- **Colormaps:** use perceptually uniform maps (`viridis`, `magma`, `cmocean.*`,
  diverging `RdBu_r`). **No `jet`.**
- **Figures:** dpi 150 for drafts, 300 for final; colorbar labels include
  units; title format `"<variable> — <run> — <period>"`.
- **Style:** format with `uv run ruff format .`; lint with
  `uv run ruff check .`; NumPy-style docstrings; type hints where they help.

## What NOT to do

- Don't rewrite raw WRF files.
- Don't commit NetCDF / HDF / GRIB / other large binaries.
- Don't commit a notebook whose stored outputs don't match its code.
- Don't add a runtime dep without `uv add` + committing the updated `uv.lock`.
- Don't `pip install` into the env directly — use `uv add`.
- Don't hardcode user-specific paths; use `$WCM_WRF_DATA` and friends.
- Don't run heavy compute on the login node — submit via SLURM.

## Before declaring a task done

- **Notebook changes:** `Restart Kernel & Run All`, confirm it runs clean and
  outputs render as expected. Save.
- **Code changes in `wcm_eval/`:** `uv run ruff check .` passes. When a test
  suite exists, `uv run pytest -q` passes.
- **Any change touching deps:** `uv.lock` is committed and `uv sync` on a
  fresh clone reproduces the env.
