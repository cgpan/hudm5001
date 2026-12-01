# AGENTS.md: dropout-demo

## Project
HUDM 5001 demo: which first-semester and financial factors relate to dropout?
Readers are Python beginners, so keep code simple and commented.

## Folders
- data/raw/: original CSVs. Read-only: never edit, move, or delete.
- data/processed/: cleaned data written by src/clean.py
- src/: functions with docstrings
- tests/: pytest files named test_*.py
- outputs/figures/: .png for reports, .html for interactive charts

## Environment
- Python: /Users/you/anaconda3/envs/hudm5001/bin/python
- Run tests: /Users/you/anaconda3/envs/hudm5001/bin/python -m pytest -q
- Don't install packages. If one is missing, stop and tell me the command.

## Rules
- Show a plan and wait for my OK before creating or changing files.
- Never delete files. Never edit a test just to make it pass.
- Use pandas, matplotlib and plotly only. Relative paths. No spaces in names.
- When you finish, list the files you changed, the commands you ran,
  and the test results.
