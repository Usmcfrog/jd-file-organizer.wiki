# Developer Guide

## Architecture

- `main.py` — Orchestrates GUI and processing.
- `ocr_module.py` — Handles text extraction.
- `llm_module.py` — Handles classification and auto-learning prompt logic.
- `jd_utils.py` — Folder tree logic and path resolution.
- `jd_gui.py` — Tkinter GUI components.

## Writing and Running Tests

- See `test_jd_utils.py` for sample tests.
- Run:
    ```bash
    python test_jd_utils.py
    ```
- All core folder-resolving logic should be covered by tests.

## Adding Features

- Submit a pull request or open an issue to discuss!
