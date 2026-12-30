# analysis-recipes

A collection of analysis recipes for corpus linguistics research using the [DAKODA](https://dakoda.org) corpora.

## Requirements

- Python 3.11 (3.11.5 or newer) to 3.14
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

## Notebooks

The notebooks are written in German, with English code. Most of them use open corpora, which are
downloaded automatically on first use and stored in `.dakoda/`.

### Corpus basics

| Notebook | Content | Colab |
|---|---|---|
| [1-1_Corpus_Basics](1-1_Corpus_Basics.ipynb) | Load a corpus, read texts, metadata and target hypotheses | [Open](https://colab.research.google.com/github/dakoda-project/analysis-recipes/blob/main/1-1_Corpus_Basics.ipynb) |
| [1-2_Filtern_Metadaten](1-2_Filtern_Metadaten.ipynb) | Select documents by metadata, e.g. CEFR level | [Open](https://colab.research.google.com/github/dakoda-project/analysis-recipes/blob/main/1-2_Filtern_Metadaten.ipynb) |
| [1-3_Belege](1-3_Belege.ipynb) | Find documents by annotations, e.g. a lemma | [Open](https://colab.research.google.com/github/dakoda-project/analysis-recipes/blob/main/1-3_Belege.ipynb) |
| [1-4_Corpora](1-4_Corpora.ipynb) | Compare text lengths across corpora | [Open](https://colab.research.google.com/github/dakoda-project/analysis-recipes/blob/main/1-4_Corpora.ipynb) |
| [1-5_Metadata_Advanced](1-5_Metadata_Advanced.ipynb) | Explore all metadata and the metadata schema | [Open](https://colab.research.google.com/github/dakoda-project/analysis-recipes/blob/main/1-5_Metadata_Advanced.ipynb) |

### Text analysis and visualization

| Notebook | Content | Colab |
|---|---|---|
| [2-1_TextVisualization](2-1_TextVisualization.ipynb) | Highlight sentences, lemmas and POS tags in a text | [Open](https://colab.research.google.com/github/dakoda-project/analysis-recipes/blob/main/2-1_TextVisualization.ipynb) |
| [2-2_Complexity_Analysis](2-2_Complexity_Analysis.ipynb) | Compare readability across CEFR levels | [Open](https://colab.research.google.com/github/dakoda-project/analysis-recipes/blob/main/2-2_Complexity_Analysis.ipynb) |
| [2-3_CAS_low_level_access](2-3_CAS_low_level_access.ipynb) | Work directly with the CAS format | [Open](https://colab.research.google.com/github/dakoda-project/analysis-recipes/blob/main/2-3_CAS_low_level_access.ipynb) |
| [2-4_Sentence_visualization](2-4_Sentence_visualization.ipynb) | Browse the dependency trees of a text interactively | [Open](https://colab.research.google.com/github/dakoda-project/analysis-recipes/blob/main/2-4_Sentence_visualization.ipynb) |

### DAKODA-specific annotations

| Notebook | Content | Colab |
|---|---|---|
| [3-1_Dakoda_Belege](3-1_Dakoda_Belege.ipynb) | Find and highlight acquisition stages | [Open](https://colab.research.google.com/github/dakoda-project/analysis-recipes/blob/main/3-1_Dakoda_Belege.ipynb) |
| [3-2_Dakoda_Stage_Stats](3-2_Dakoda_Stage_Stats.ipynb) | Compare acquisition stages across corpora (**restricted data**) | [Open](https://colab.research.google.com/github/dakoda-project/analysis-recipes/blob/main/3-2_Dakoda_Stage_Stats.ipynb) |
| [3-3_Dakoda_TextVisualization](3-3_Dakoda_TextVisualization.ipynb) | Highlight acquisition stages in a text | [Open](https://colab.research.google.com/github/dakoda-project/analysis-recipes/blob/main/3-3_Dakoda_TextVisualization.ipynb) |
| [3-4_Longitudinal](3-4_Longitudinal.ipynb) | Find several texts by the same learner (**restricted data**) | [Open](https://colab.research.google.com/github/dakoda-project/analysis-recipes/blob/main/3-4_Longitudinal.ipynb) |

### Python basics

[python_basics/](python_basics/) contains an introduction to Python for corpus linguistics (notebooks A to G).

### Restricted corpora

Notebooks 3-2 and 3-4 need corpora with restricted access. You have to obtain these yourself and
place them in `data/`. The notebooks explain which corpora are needed and where to put them.

## Other folders

- `example_data/`: 10 documents from the FA-KOEX-L2 corpus (Kobalt-DaF-Korpus Extension, CC BY-NC 4.0)
- `internal/`: statistics over all DAKODA corpora, needs a local copy of the full collection
- `res/`: logo and type systems
