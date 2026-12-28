# Starter for the Local AI assistants final project

This is not the start of your own repository. Clone it **beside** yours:

```text
git clone https://github.com/pherwerz-lms/local-assistant-final-project-starter.git
```

| Path | What it is |
| --- | --- |
| `shopdesk/` | The supplied product, if you have none of your own: a catalogue of 12 parts, a program that puts a plan in order, and a workspace in memory. It is the one from AI engineering 5. |
| `tests/` | Tests for Shopdesk |
| `check_handin.py` | Checks your folder `handin/`. The automatic checks on the platform are this same file. |
| `report-template.md` | The headings of the report, with one question under each |
| `pyproject.toml`, `.gitignore` | To copy into your own repository, if you work in Python |

## What is not in here

There is no assistant in this repository: no prompt, no model call, no approval, no audit log, no undo for a whole plan, no storage, no roles, no requests and no saved runs. That is your project. You may bring the code that **you** worked with in AI engineering 5. It has no roles, no recorded yes, no audit log and no attacks, so it is a beginning and not a hand-in.

Shopdesk alone is not enough either. If you use it, you add at least two parts of your own to `shopdesk/catalog.json`.

## The check

Start it in the main folder of **your** repository:

```text
uv run python ../local-assistant-final-project-starter/check_handin.py
```

It needs Python 3.11 or newer, and nothing else. It reads the folder `handin/`, changes nothing and sends nothing. It prints one fixed line when all is well, and otherwise one line for each problem.

## Licence

The code in this repository is under the MIT licence: see `LICENSE`. You may copy, change and publish it, as long as the notice stays.
