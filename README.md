# AURA — Agent Understanding & Reliability Assistant

A small research agent built from scratch (no frameworks), evolving release by release into a reliable, observable, production-ready agent.

## Status
**v0.1 — Project setup.** No agent logic yet.

## Setup
```bash
git clone https://github.com/5Malav/AURA.git
cd AURA
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # then add your Anthropic API key
python src/config.py        # no output = configuration OK
```

## Project structure
```
aura/
├── src/config.py      # settings; fails fast if API key is missing
├── notes/notes.md     # learning notes
├── .env.example       # template for required secrets
├── requirements.txt   # Python dependencies
└── CHANGELOG.md       # changes per release
```

## Evaluation
Not applicable yet. The fixed 10-question evaluation dataset is introduced in v0.8.

## Roadmap
v0.1 Setup → v0.2 First LLM call → v0.3 Structured outputs → v0.4 Tool calling → v0.5 Agent loop → v0.6 Safety limits → v0.7 Logging → v0.8 Evaluation → v0.9 Recovery → v1.0 Production release