## Layout

- `.claude-plugin/plugin.json`: the plugin manifest.
- `skills/modwright/SKILL.md`: the skill. `skills/modwright/scripts/mw.py`: the script.
- `tests/test_mw.py`: pytest tests.
- `evals/evals.json` and `evals/fixtures/`: eval cases on fake installs (`farm`, `arena`, `rpg`).
- `RESEARCH.md`, `LEARNINGS.md`, `TESTS.md`, `evergreen.json`: the evergreen upkeep files.

## Tests

There is no CI; run the tests locally before merging.

<!-- snippets: skip (pytest, counted in the wiki note) -->
```sh
python -m pytest -q
```

At 0.1.0 this reports 16 passed.
