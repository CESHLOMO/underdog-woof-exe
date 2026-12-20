# Underdog Woof — offline Windows EXE

A single `UnderdogWoof.exe` that runs [Underdog Woof](https://huggingface.co/ConwayResearch/Underdog-Woof)
text-to-speech fully offline. Python, numpy and both voices (Juno, Mira) are packed inside. No install, no internet.

## Download

Get `UnderdogWoof.exe` (or the zip with `LICENSE`/`NOTICE`) from the
[latest release](https://github.com/CESHLOMO/underdog-woof-exe/releases/latest).

## Use

- **Double-click** `UnderdogWoof.exe` → type text → **Speak** or **Save as WAV**.
- **Command line:**
  ```
  UnderdogWoof.exe --text "Your order ships on March 3rd." --out hello.wav --voice mira --seed 0
  ```
  Options: `--voice juno|mira` (default `juno`), `--seed N` (same seed and text give the same audio),
  `--out file.wav` (default `woof.wav`), `--no-normalize` (turn off the built-in text normalizer).

The first run takes a few seconds while Windows unpacks the bundled files.

## Build

GitHub Actions (`.github/workflows/build.yml`) downloads the model at build time on a Windows runner and
packs it with PyInstaller. The model weights are not stored in this repository.

## License

The model is © ConwayResearch / Underdog under the **Underdog Non-Commercial License 1.0**: personal,
research, teaching and non-profit use only, with credit. Commercial use (a paid product, an ad, a monetized
video) needs a license from Underdog. Credit means "Underdog Woof" or "underdog.ai" in the title or description
of anything you publish with its audio. Do not use Woof or its audio to train, fine-tune or distill another
speech or audio model. See the [model card](https://huggingface.co/ConwayResearch/Underdog-Woof) and the
`LICENSE`/`NOTICE` files shipped next to the EXE.
