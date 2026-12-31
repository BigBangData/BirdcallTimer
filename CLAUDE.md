# CLAUDE.md

This file provides guidance for AI assistants (Claude, Copilot, etc.) working in this repository.

## Project Overview

**BirdcallTimer** is a Python-based sit/stand timer that plays random birdcalls and displays bird information, designed to help users learn birdcalls while regulating a sit/stand desk routine.

## Running the App

```bash
# Activate the conda environment first
conda activate py38

# Run via bash script (recommended)
bash run.sh <first_action {sit|stand}> <mins1 (0-90)> <mins2 (0-90)> <times (1-10)>

# Example: sit 45 mins, stand 10 mins, repeat 3 times
bash run.sh sit 45 10 3
```

The `run.sh` script activates the `py38` conda environment and runs `app.py` unbuffered.

## Environment Setup

Uses a **conda virtual environment** named `py38` (Python 3.8).

```bash
conda create -n py38 python=3.8
conda activate py38
conda install pyaudio pandas jupyter pillow
pip install wave tk simpleaudio pydub
```

To reproduce the exact environment from the spec file:
```bash
conda install --file spec-file.txt
```

## Project Structure

- `app.py` — Main application: argument validation, audio playback, tkinter GUI
- `run.sh` — Bash entry point that activates the conda env and calls `app.py`
- `audio/mp3/` — Bird call MP3 files organized by species code (e.g., `amerob/` for American Robin)
- `audio/wav/` — Converted WAV files used for playback
- `csv/` — Metadata CSVs: `chosen.csv`, `pic_metadata.csv`, `rec_metadata.csv`
- `img/ebird/` — Bird images
- `extra/` — Utility and older scripts
- `mp3-to-wav.py` — Converts MP3 recordings to WAV format
- `jpg-to-png.py` — Converts bird images from JPG to PNG
- `Adding Recordings and Pictures.ipynb` — Notebook for adding new bird data

## Key Dependencies

| Package | Purpose |
|---|---|
| `simpleaudio` | Audio playback |
| `pydub` | Audio format conversion |
| `pandas` | CSV/metadata handling |
| `tkinter` | GUI display |
| `pyaudio` | Audio I/O |

## CLI Arguments (app.py)

| Argument | Type | Valid Range | Description |
|---|---|---|---|
| `first_action` | str | `sit` or `stand` | Which action to start with |
| `mins1` | float | 0–90 | Duration in minutes for first action |
| `mins2` | float | 0–90 | Duration in minutes for second action |
| `times` | int | 1–10 | Number of sit/stand cycles |

## Code Conventions

- Python 3.8 compatible code
- Input validation via `validate_number()` and `check_args()` in `app.py`
- Bird species identified by short alpha codes (e.g., `amerob` = American Robin)
- Audio and image assets are stored alongside CSV metadata linking species codes to file paths
