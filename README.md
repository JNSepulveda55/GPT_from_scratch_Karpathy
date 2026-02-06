# Mini GPT (Karpathy tutorial) 🚀

A small, educational implementation of character-level language models based on Andrej Karpathy's tutorial video series.

**Source / Reference**
- Video: Andrej Karpathy — "The AI Epiphany" (mini-GPT / transformer tutorial)
  - https://www.youtube.com/watch?v=kCc8FmEb1nY&list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ&index=8

## Overview
This repo contains two simple example models used for learning purposes:

- `bigram.py` — a tiny bigram language model (very small, good for learning and quick experiments)
- `gpt.py` — a small GPT-style model following Karpathy's notebook
- `input.txt` — training data (tiny Shakespeare text used in the tutorial)
- `gpt_model.pth` — (optional) trained model checkpoint (ignored by default)

## Quickstart ✅
1. Create and activate a virtual environment (recommended):

```bash
python -m venv .venv
source .venv/bin/activate
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Run the small demo:

```bash
python bigram.py
```

4. Train the GPT variant (longer):

```bash
python gpt.py
```

Note: `gpt.py` will save a checkpoint `gpt_model.pth` when training completes. It's added to `.gitignore` so large binaries are not accidentally committed.

## Notes & Attribution ✨
- This project is for educational purposes and follows the code in Andrej Karpathy's tutorial.

## License
This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.