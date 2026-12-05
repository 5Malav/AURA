# Changelog

## [v0.1] — 2026-12-05
### Added
- Project structure (`src/`, `notes/`)
- Python virtual environment (Python 3.11.9)
- `.gitignore` protecting secrets, virtual environment and logs
- `.env.example` template for the Anthropic API key
- `src/config.py` — loads settings from `.env`, fails fast if the key is missing
- `requirements.txt` with `python-dotenv`