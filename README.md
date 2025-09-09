# LearnTiny LLM (Jupyter Edition)

A 10-minute Socratic tutor using LLMs inside a single Jupyter notebook. Works offline with a deterministic mock model; optionally uses OpenAI if `OPENAI_API_KEY` is set.

## Requirements
- Python 3.11.x (recommended)
- See `requirements.txt` for pinned packages

## Quickstart
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
# optional
export OPENAI_API_KEY=YOUR_KEY
jupyter notebook learn_tiny_llm.ipynb
```

## Contents
- `learn_tiny_llm.ipynb`: The end-to-end tutorial (pre-quiz → explanation → Socratic step → post-quiz → spaced repetition)
- `requirements.txt`: Pinned deps for reproducibility

## Offline vs Online
- Offline: mock model is used automatically (deterministic outputs)
- Online: set `OPENAI_API_KEY` to use OpenAI backend (model name from `OPENAI_MODEL`, default `gpt-4o-mini`)

## License
MIT
