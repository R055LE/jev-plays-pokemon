# Jev Plays Pokemon Blue

The turn loop in `src/jev_plays_pokemon/main.py` reads game state, asks Jev
for an action, drives PyBoy and appends one JSON record per turn. Keep
provider calls in `decision.py`, emulator controls in `emulator.py` and
stuck recovery in `progress.py`.

## Offline tests

Use Python 3.10 or newer. In a virtual environment, install the development
dependencies with `python -m pip install -e ".[dev]"` and run
`python -m pytest`. Keep tests offline with the fake clients and emulators
in `tests/`. They need no ROM or credentials.

## Live runs

Only run the live harness when requested. Use a legally owned ROM supplied
by the user. Keep ROMs, saves and turn logs outside the checkout. Leave
`TYPESAFE_API_KEY` in the runtime environment. Never print or commit it.

Follow the CLI example in `README.md`. Set a positive `--max-turns` limit
and give `--log` a fresh path. Without a limit the loop runs until
interrupted, and each new game appends to any existing log.
