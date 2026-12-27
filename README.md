# analysis-recipes

A collection of analysis recipes for corpus linguistics research using the Dakoda corpus platform.

## Requirements

- Python 3.11 to 3.13
- [uv](https://docs.astral.sh/uv/getting-started/installation/) (recommended) or pip

## Installation

### With uv (recommended)

```bash
uv sync
```

This creates a virtual environment in `.venv` with the exact versions from `uv.lock`.
For the notebooks in `python_basics/`, use `uv sync --extra python-basics`.

### With pip

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install .               # with python_basics: pip install ".[python-basics]"
```

### Using a local version of dakoda-core

By default, the published `dakoda-core` from PyPI is used. To try the notebooks with a
local checkout next to this repository, without changing any project files:

```bash
uv run --with-editable ../dakoda-core jupyter lab
```

## Usage

```bash
uv run jupyter lab
```

With pip, activate the environment and run `jupyter lab`.

The available recipes are organized by topic:
- **1-x**: Corpus basics and data exploration
- **2-x**: Text analysis and visualization
- **3-x**: Dakoda-specific analysis recipes
- **LisaDiss**: Dissertation-specific analyses

## Project Structure

- `1-*.ipynb` - Basic corpus analysis notebooks
- `2-*.ipynb` - Text visualization and analysis
- `3-*.ipynb` - Dakoda-specific recipes
- `python_basics/` - Python fundamentals for corpus linguistics
- `data/` - Corpus data files
- `res/` - Resources (type systems, logos)
- `recipe_util.py` - Utility functions for analysis

## License

See LICENSE file for details.