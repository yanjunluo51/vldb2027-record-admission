# Record Admission and Evaluation Targets Shape Query Scores in LLM Extraction Pipelines

Supplemental material and reproducibility artifact for the VLDB 2027 Experiment, Analysis & Benchmark submission of the same title.

## Download

The supplement can be read directly. It is attached to release **v1.90** as `record-admission-supplement-v1.90.pdf`:

https://github.com/yanjunluo51/vldb2027-record-admission/releases/download/v1.90/record-admission-supplement-v1.90.pdf

The complete artifact is attached to the same release:

https://github.com/yanjunluo51/vldb2027-record-admission/releases/tag/v1.90

- File: `record-admission-artifact-v1.90.zip` (about 490 MB)
- SHA-256: `ffb239c1117a246727404ee7f31914796e3f04280a3b166acb1691add092ca4b`
- Supplement PDF SHA-256: `9fa65f2d54d67cdc5f8e000dfc7371fd0d5ca9c6641df80abfc79bbd05c862fe`

## Quick start

Run these commands in the extracted archive. They repeat the steps in `README.md` inside the archive, which explains each step.

```sh
python3 verify_manifest.py
python3 -m venv reproducibility/clean_env
reproducibility/clean_env/bin/python -m pip install -r reproducibility/requirements-cpu.txt
reproducibility/clean_env/bin/python -m pip check
reproducibility/clean_env/bin/python -B reproducibility/configure_paths.py
reproducibility/clean_env/bin/python reproduce.py --bc5cdr-only
reproducibility/clean_env/bin/python reproduce.py --review-followup-only
reproducibility/clean_env/bin/python reproduce.py --all
```

Dependency installation uses the network. The replay uses saved data and needs no new inference, GPU, model weights or paid API. PDF checks need `pdflatex` with the packages loaded by the paper sources, and Poppler.

## Contents of the archive

- `paper/`: the paper, its LaTeX sources and the supplement (`paper/supplement/main.pdf`).
- `reproducibility/`: all saved model outputs, references, analysis code and frozen protocols for the news, literary, relation-extraction and DocETL experiments.
- `bc5cdr/`: the frozen protocol, the 2,480 saved requests and the offline analysis of the BC5CDR audit.
- `reporting/`: the reporting template and a filled BC5CDR example.

## Licenses

The archive combines components under different terms. See `LICENSE.md` and `LICENSES_AND_SCOPE.md`.

Earlier releases contain earlier versions of the paper and the artifact.
