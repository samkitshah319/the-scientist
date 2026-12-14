# The Scientist

A Python library that helps data scientists and business users build quick heuristic
models and small, intuitive models (rules, thresholds, segment baselines, shallow trees,
simple linear/logistic models). Interpretability and simplicity come before raw accuracy.

## Rules
- Do not write feature code until the user asks; scaffolding and planning only otherwise.
- Use `uv` for everything: `uv add <pkg>`, `uv run pytest`, `uv run ruff check .`.
- Python 3.10+. Library code lives in `src/the_scientist/`, tests in `tests/`.
- Core dependencies are pandas, numpy and scikit-learn. Ask before adding a new runtime dependency.
- Public APIs take a pandas DataFrame and return results a non-expert can read
  (plain-language rules, tables), not just arrays.
- Every model must be explainable: it can print or return its logic in human-readable form.
- Never load untrusted model files with `pickle`/`joblib`; prefer plain JSON for saved models.
- Keep functions small, typed, with docstrings. Ruff must pass.
- Commit on a feature branch, not directly on `main`, once development starts.

## Subagents
- `scientist-code-reviewer`: review changes before committing or merging.
- `scientist-security-reviewer`: audit for security issues (file loading, eval, data leaks).
