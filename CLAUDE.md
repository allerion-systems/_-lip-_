# CLAUDE.md

Guidance for AI assistants working in this repository.

## Project Identity

This repo is **Piper** (package name `piper-tts`, PyPI project `OHF-voice/piper1-gpl`), a fast, local neural
text-to-speech (TTS) engine maintained under the Open Home Foundation (originally by the Home Assistant
authors). It synthesizes speech from text using ONNX voice models, with [espeak-ng](https://github.com/espeak-ng/espeak-ng)
embedded via a small C bridge (`espeakbridge.c`) for phonemization. It ships as:

- A Python package/CLI (`python -m piper`, entry point `piper`)
- An HTTP server (`piper.http_server`, optional `[http]` extra)
- A C/C++ embeddable library (`libpiper/`)
- A training pipeline for new voice models (`piper.train`, optional `[train]` extra, based on VITS)

License is **GPL-3.0-or-later** (see `COPYING`) — this is the "GPL" fork/successor of the original Piper project
(hence `piper1-gpl`).

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.9–3.13 (core), C (`espeakbridge.c`), C++ (`libpiper/`) |
| ML inference | ONNX Runtime (`onnxruntime`) |
| Phonemization | Embedded espeak-ng (built from source via CMake `ExternalProject`), plus optional `g2pW`-based Chinese pinyin phonemizer |
| Build system | `scikit-build-core`/`scikit-build` + CMake + Ninja (compiles the `espeakbridge` C extension against a vendored espeak-ng) |
| Packaging | `setuptools` (`setup.py`), wheels built cross-platform via `cibuildwheel` |
| HTTP server | Flask (optional `[http]` extra) |
| Training | PyTorch + PyTorch Lightning + Cython (`monotonic_align`), VITS-based architecture (`src/piper/train/vits/`) |
| Testing | pytest |
| Linting/formatting | black, isort, flake8, pylint, mypy |
| CI | GitHub Actions (`.github/workflows/`) |
| Container | Docker (multi-stage build → slim runtime image) |

## Directory Structure

```
src/piper/              Main Python package
  __main__.py            CLI entry point (piper.__main__:main)
  voice.py                PiperVoice: loads ONNX model + synthesizes AudioChunks
  config.py                PiperConfig / SynthesisConfig dataclasses (model + inference settings)
  const.py                 Constants (BOS/EOS/PAD phoneme tokens, etc.)
  phoneme_ids.py            Maps phonemes -> integer ids using the model's phoneme_id_map
  phonemize_espeak.py        espeak-ng-based phonemizer (wraps the espeakbridge C extension)
  phonemize_chinese.py       g2pW-based Chinese pinyin phonemizer (optional `[zh]` extra)
  espeakbridge.c / .pyi       C extension bridging CPython <-> embedded espeak-ng (built via CMake)
  audio_playback.py          Local audio playback helper for the CLI
  http_server.py             Flask-based HTTP TTS server (`piper.http_server`)
  download_voices.py          Voice model downloader (`piper.download_voices`)
  patch_voice_with_alignment.py  Alignment-related model patching utility
  tashkeel/                  Arabic diacritization submodule (ONNX-based)
  train/                     Training pipeline (`[train]` extra)
    vits/                     VITS model implementation (models, losses, transforms, monotonic_align/…)
    export_onnx.py             Exports a trained checkpoint to ONNX for inference
    export_generator.py
  templates/, img/            Assets for the built-in HTTP server web UI
libpiper/                C/C++ embeddable Piper library (separate CMake project, see libpiper/README.md)
tests/                    pytest suite (unit tests + a small bundled ONNX test voice)
script/                   Dev workflow entry points (see Commands below) — thin wrappers that use `.venv` if present
docs/                     User-facing docs (CLI, HTTP API, Python API, building, training, voices, alignments)
docker/                   `entrypoint.sh` for the Docker image (speak / download / server subcommands)
etc/                      Static assets (logo)
.github/workflows/        CI: test.yml (PR tests), wheels.yml (manual wheel build), publish.yml (tag-triggered release)
CMakeLists.txt            Builds the espeakbridge extension, vendoring espeak-ng via ExternalProject
build_monotonic_align.sh  Cythonizes the VITS monotonic_align extension (training only)
```

There is no `docs/PLANS.md`-driven roadmap process evidenced beyond that one file existing — check `docs/PLANS.md` directly if relevant.

## Install & Run Locally

There is no `npm`/`pnpm` here — everything goes through the `script/*` Python wrappers, which create/reuse a
`.venv` in the repo root automatically.

```sh
# One-time dev environment setup (creates .venv, installs -e .[dev])
script/setup --dev            # add --train for training deps, --zh for Chinese phonemizer, --torch-cpu for CPU-only torch

# Build the native espeak-ng-backed extension (required before running from source)
script/dev_build               # equivalent to: python setup.py build_ext --inplace

# Run the CLI
script/run --help
script/run -m <model.onnx> -f out.wav -- "Hello there"

# Run the HTTP server
script/run_http_server --help

# Download voice models
script/download_voices --help
```

Manual (non-script) equivalent, per `docs/BUILDING.md`:

```sh
python3 -m venv .venv && source .venv/bin/activate
python3 -m pip install -e .[dev]
python3 setup.py build_ext --inplace   # or: script/dev_build
python3 -m piper --help
```

System build dependencies (native extension): `build-essential`, `cmake`, `ninja-build` (see `docs/BUILDING.md`
and the `Dockerfile` builder stage). The build vendors and compiles espeak-ng from source via CMake
`ExternalProject_Add` (pinned commit in `CMakeLists.txt`) — this is not a system package dependency.

Training extras (`script/setup --train`) additionally require Cythonizing the monotonic alignment module:

```sh
./build_monotonic_align.sh
script/train --help          # python -m piper.train fit
script/export --help         # python -m piper.train.export_onnx
```

## Tests / Lint / Typecheck

```sh
script/test [pytest-args...]   # python -m pytest tests
script/lint                    # black --check, isort --check, flake8, pylint, mypy (over src/piper + tests)
script/format                  # black + isort (writes changes)
```

- `pytest.ini` ignores `tests/test_chinese_phonemizer.py` by default (only run explicitly / in CI where `[zh]` is installed).
- `mypy.ini` excludes `src/piper/train/vits` (the VITS training internals) from typechecking.
- `pylintrc` ignores `espeakbridge.pyi`, `src/piper/train/vits`, and `src/piper/train/vits/monotonic_align`.
- `tox.ini` exists for testing built wheels across Python 3.9–3.13 but references a specific pinned wheel filename — treat it as a legacy/manual tool, not the primary CI path.
- CI (`test.yml`) runs on Ubuntu only, via `script/setup --dev --zh --torch-cpu && script/dev_build && script/test`.

## Architecture & Conventions

- **Inference path**: `PiperConfig`/`SynthesisConfig` (dataclasses in `config.py`) configure a `PiperVoice`
  (`voice.py`), which phonemizes text (espeak-ng, Chinese pinyin via g2pW, or raw IPA text — see `PhonemeType`),
  maps phonemes to ids (`phoneme_ids.py`), and runs the ONNX model via `onnxruntime`, yielding `AudioChunk`s.
- **Phoneme type is a closed enum** (`PhonemeType`: `ESPEAK` / `TEXT` / `PINYIN`) — new phonemization backends
  extend this enum plus a dedicated `phonemize_*.py` module, not ad-hoc string branching.
- **espeak-ng is embedded, not shelled out to.** All espeak interaction goes through the compiled
  `espeakbridge` C extension (`espeakbridge.c`/`.pyi`), guarded by a module-level lock
  (`_ESPEAK_PHONEMIZER_LOCK` in `voice.py`) since the underlying espeak-ng instance is not thread-safe.
  Don't add a second/parallel espeak invocation path.
- **Native extension boundary**: `espeakbridge` uses Python's Limited API/Stable ABI (see `docs/BUILDING.md`
  "Design Decisions") specifically so wheels don't need per-Python-version builds — keep any C-extension changes
  Limited-API-compatible.
  `CMakeLists.txt` pins an exact espeak-ng git commit/date; bumping it is a deliberate, reviewed change (see
  `cb59d2d Bump espeak-ng version` in history), not incidental.
  `libpiper/` is a separate, parallel C/C++ embeddable library (own `CMakeLists.txt`, own `README.md`) — it is
  not simply "the Python bindings," treat it as an independent consumer of the same model format.
- **Training vs. inference are separated by extras.** Runtime/CLI/HTTP code (`src/piper/*.py`) has minimal
  dependencies (`onnxruntime`, `pathvalidate`); the whole `train/` subtree (PyTorch, Lightning, Cython) is only
  installed via the `[train]` extra and is excluded from mypy/pylint. Don't add training-only imports to the
  inference path or vice versa.
- **`script/*` wrappers are the canonical dev entry points** — each is a thin Python script that prefers
  `.venv/bin/python` if present, else falls back to `python3`. Prefer adding new dev workflows as another
  `script/<name>` wrapper over ad hoc shell instructions.
- **Config round-trips through `PiperConfig.from_dict`/`to_dict`** against the on-disk `*.onnx.json` model
  config format — keep both directions in sync when adding config fields, and default new fields so old model
  configs still load.
- **Docker image** (`docker/entrypoint.sh`) exposes three subcommands only: `speak`, `download`, `server`,
  mapped onto `piper`, `piper.download_voices`, `piper.http_server` respectively, all rooted at `/data` for
  model/data storage. Multi-stage build: builder stage compiles a wheel via `script/setup`/`script/dev_build`/
  `script/package`, runtime stage just `pip install`s that wheel + Flask.

## Commit Conventions

No `CONTRIBUTING.md` exists. `git log` shows short, imperative-mood commit subjects (e.g. `Fix training`,
`Bump espeak-ng version`, `Add vowel clustering`, `Move version outside matrix`) — **not** Conventional Commits
(no `feat:`/`fix:` prefixes). Merge commits from PRs are kept (not squashed) on `main`. Match this plain,
terse, imperative style for new commits.

## Release Process (informational — do not act on this unprompted)

Releases are tag-triggered (`v*.*.*` on `main`) via `publish.yml`, which cross-verifies the tag against the
`version` string hard-coded in `setup.py`, requires a matching `## <version>` section in `CHANGELOG.md` (used
verbatim as GitHub release notes), builds wheels for Linux/macOS/Windows via `cibuildwheel`, and publishes to
PyPI via OIDC trusted publishing. `CHANGELOG.md` and `setup.py`'s `version` must be bumped together before
tagging.

## Things to Know Before Editing

- **Don't hand-edit generated/vendored output**: `src/piper/espeak-ng-data/` (copied out of the vendored
  espeak-ng build by CMake), `_skbuild/`, `build/`, `*.egg-info/`, `src/piper/train/vits/monotonic_align/core.c`
  and `core*.so` (Cython-generated), and `dist/` are all gitignored build artifacts.
- **`espeakbridge.pyi`** is excluded from lint/type-check config lists but should still be kept consistent with
  `espeakbridge.c`'s actual exposed surface.
- **No `.env`/secrets in this repo** — nothing in the codebase reads environment-based credentials; PyPI
  publishing uses GitHub OIDC trusted publishing (no stored token).
  `--data-dir` (CLI/server/download flags) is a local filesystem path for models/voices, not a secret.
- **GPL-3.0-or-later licensing**: this is a "GPL" fork (`piper1-gpl`) distinct from any historically
  differently-licensed Piper releases — be deliberate about license headers/attribution if adding new files.
- **Single package, not a monorepo/workspace** — one `pyproject.toml`/`setup.py` at the repo root; `libpiper/`
  has its own independent `CMakeLists.txt` and is not wired into the Python package's build.
