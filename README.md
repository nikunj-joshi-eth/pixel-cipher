<h1 align="center">Pixel Cipher</h1>

<p align="center">
  <em>Image encryption using XOR keystream and pixel shuffling — with a friendly CLI, real tests, and CI.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.9%2B-blue" alt="Python"/>
  <img src="https://img.shields.io/badge/license-MIT-green" alt="License"/>
  <img src="https://github.com/nikunj-joshi-eth/pixel-cipher/actions/workflows/tests.yml/badge.svg" alt="Tests"/>
</p>

## See it in action

| Original | Encrypted |
|----------|-----------|
| ![original](assets/sample_original.png) | ![encrypted](assets/sample_encrypted.png) |

## Features

- **XOR keystream** — deterministic SHA-256-based keystream XORed with every pixel byte.
- **Pixel shuffle** — deterministic permutation of pixel positions using a seed.
- Decrypt with the same key or seed to recover the RGB pixels exactly.
- Simple CLI, unit-tested with `pytest`, CI on Python 3.9 – 3.12.

## Installation

Use Python 3.9 or later. The development install includes pytest.

```bash
git clone https://github.com/nikunj-joshi-eth/pixel-cipher.git
cd pixel-cipher
python -m venv .venv
source .venv/bin/activate  # In PowerShell, use .\.venv\Scripts\Activate.ps1 instead
python -m pip install -e ".[dev]"
```

## Usage

Use lossless PNG for both outputs. JPEG compression changes pixel values and
can prevent exact recovery. Both algorithms convert input to RGB, so alpha,
metadata and original file encoding are not preserved.

```bash
# XOR encrypt / decrypt
pixel-cipher encrypt --algo xor --key "hunter2" -i assets/sample_original.png -o examples/out_xor.png
pixel-cipher decrypt --algo xor --key "hunter2" -i examples/out_xor.png -o examples/out_xor_decoded.png

# Pixel shuffle
pixel-cipher encrypt --algo shuffle --seed 42 -i assets/sample_original.png -o examples/out_shuffle.png
pixel-cipher decrypt --algo shuffle --seed 42 -i examples/out_shuffle.png -o examples/out_shuffle_decoded.png
```

## Testing

```bash
pytest -v
```

## Project structure

```
pixel-cipher/
├── src/pixel_cipher/
│   ├── __init__.py
│   ├── cipher.py        # XOR + shuffle primitives
│   └── cli.py           # CLI entry point
├── tests/test_cipher.py
├── examples/demo.py     # generates the before/after images in assets/
├── assets/              # sample images used in README
├── .github/workflows/tests.yml
├── pyproject.toml
├── requirements.txt
├── LICENSE
└── README.md
```

## Security note

**For education only. Do not use Pixel Cipher for sensitive images.**
Reusing an XOR key repeats the keystream. Shuffling preserves the image's
colour histogram. Neither algorithm detects tampering or warns you about a
wrong key or seed. For sensitive data, use authenticated encryption from a
vetted library such as `cryptography` or `libsodium`.

## License

MIT © Nikunj Joshi
