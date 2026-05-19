# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

A teaching project, not production code. The author is using it to teach his kids (Amelia, Jasper) and his dad some basic Python by building a small Flask API for NFL data. The long-term goal is to replace fragile web-scraping for a football simulation with a real API, but everything currently in the repo is at the "hello world" / first-endpoint stage. Keep that in mind when proposing changes — favor simple, didactic code over idiomatic-but-dense patterns, and keep explanations close to the code (the existing `example.py` uses triple-quoted block comments above each section).

The README contains assignments ("Homework 1") given to the family. If asked to implement homework, add new endpoints to `example.py` rather than splitting them into separate files — the learners are expected to see everything in one place.

## Commands

All workflow goes through the Makefile:

- `make setup` — create `venv/` and `pip install -r requirements.txt`. Tries `python3` first, falls back to `python`.
- `make run` — activate venv and run `flask --app example run` (serves at `http://127.0.0.1:5000/`).
- `make clean` — remove `venv/`.

There is no lint, no test runner, and no formatter configured. Don't introduce them unless the user asks.

## Code shape

- `example.py` — the only application file. Defines `app = Flask(__name__)` and a single `/` route handling both GET (`?name=...`) and POST (`{"name": "..."}`) and returning an HTML `<p>`.
- `requirements.txt` — just `flask`.
- The `.flaskenv`-style command is hardcoded in the Makefile as `flask --app example run`, so the entry-point module name is `example` (the filename without `.py`). If you rename it, update the Makefile.

## Conventions worth preserving

- Endpoints return small HTML snippets (`<p>...</p>`), not JSON, because that's what the kids see in the browser. Don't switch to `jsonify` unless the task specifically requires it.
- Defaults are shown to the learner (e.g. `request.args.get("name", "Guest")`). When adding endpoints, mirror that style: handle the missing-input case explicitly with a friendly message rather than raising.
- The existing route accepts both GET and POST in one handler. New routes in the homework are expected to follow the same shape.
