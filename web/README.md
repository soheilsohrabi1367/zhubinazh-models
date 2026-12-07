# Voice packages for the web app (PWA)

The same packages as release v1, in a form a web page may download (files in the repository are served with CORS by
raw.githubusercontent.com; release downloads are not). The app checks every file against the SHA-256 it knows.

- `semantic/`: Xenova/multilingual-e5-small (int8). `onnx/model_quantized.onnx` is split in two parts (GitHub refuses files over 100 MB); the app joins them.
- `semantic-fa-en/`: the same model with only the Persian and English pieces of its word table (113,548 of 250,002 rows, each kept row unchanged; 2026-12-07), for iPhone and iPad, where the full one does not fit in Safari's memory together with the speech model.
- `vosk-fa.tar.gz`: vosk-model-small-fa-0.42 (its `test/` folder left out).
- `vosk-en.tar.gz`: vosk-model-small-en-us-0.15, unchanged.
