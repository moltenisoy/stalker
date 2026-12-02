# Stalker

Stalker is a Windows desktop launcher built with PySide6. It opens from a global
hotkey (`Ctrl+Space` by default) and gives quick access to apps, files, snippets,
clipboard history, quick links, macros, an AI assistant, and system health tools.

## Features

- Global hotkey launcher
- App launcher with aliases
- File indexer and search
- Clipboard history and snippets
- Quick links and macros
- AI assistant (optional, needs an API key)
- System health monitoring
- Dark/light themes and configurable UI

## Requirements

- Python 3.10+
- Windows (uses `pywin32`, `keyboard`, `mouse`, `wmi`)
- Dependencies listed in `requirements.txt`

## Setup

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

## Run

```bash
python main.py
```

The app stores its data in `%USERPROFILE%\.fastlauncher\`.

## Build (optional)

```bash
pip install -r requirements-build.txt
python build_exe.py
```

The executable is created in `dist/`.

## Tests

```bash
python -m pytest
```

## Configuration

Default settings are in `config.default.json`. User settings are saved to
`%USERPROFILE%\.fastlauncher\config.json` on first run.