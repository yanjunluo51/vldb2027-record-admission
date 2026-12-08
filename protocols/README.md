# Frozen analysis protocols

Each protocol was written and hashed before any model call or computation it governs. The `.sha256` file next to each protocol holds the hash of the public copy. The release archives contain the same protocols with the scripts and results.

- N48, DocETL plan selection on CUAD (Exp. 12).
- N49, same-window regeneration and retry (Exp. 6).
- N50, gap size against partial-response share and system quality (Exp. 4). `N50_FREEZE_TIME_NOTE.md` records the file time of the freeze.
- N51, partial responses and the W/P gap for the newest Gemini Pro available on Vertex AI (Exp. 4). Pushed here before its analysis was run.

## Redaction

The public copies of N49 and N51 replace the Google Cloud project identifier with `REDACTED`. No other byte changed.

- `N49_SAME_WINDOW_RETRY_20261207.md`: original sha256 be9aec51ef99b726cebaf1ef68bea3625b12f3ab2489dfe234819a97c773aab4.
- `N51_NEWER_GEMINI_PRO_20261208.md`: original sha256 4da2117a7a4224798801cf3cbe6911c8c3764a87935f0ce01235231824448040.
