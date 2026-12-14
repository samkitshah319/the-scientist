# The Scientist

Quick, intuitive heuristic and small models for data scientists and business users.

The goal: go from a table of data to a model you can **explain in one sentence**, such as
rule-based scoring, thresholds, segment averages, or shallow trees and linear models,
without the complexity of a full ML pipeline.

> Status: project skeleton only. No modeling code yet.

## Setup

Requires [uv](https://docs.astral.sh/uv/) and Python 3.10+.

```bash
uv sync                 # create .venv and install dependencies
uv run pytest           # run tests
uv run ruff check .     # lint
uv run ruff format .    # format
```

## Layout

```
src/the_scientist/   library code
tests/               pytest tests
examples/data/       small sample datasets for demos and tests
notebooks/           exploratory notebooks
.claude/agents/      Claude Code subagents (code review, security review)
```
