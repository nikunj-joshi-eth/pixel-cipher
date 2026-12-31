# Pixel Cipher

- Keep the public API and CLI compatible with Python 3.9 and later.
- Preserve deterministic XOR and shuffle output and exact RGB round trips.
- Install with `python -m pip install -e ".[dev]"` and run `python -m pytest -v`.
- Keep runtime requirements in `pyproject.toml` and `requirements.txt` aligned.
- Describe both algorithms as educational. Use lossless PNGs for CLI checks.
- Running `examples/demo.py` overwrites the tracked samples in `assets/`.
