# Voice packages for the web app (PWA)

The same packages as release v1, in a form a web page may download (files in the repository are served with CORS by
raw.githubusercontent.com; release downloads are not). The app checks every file against the SHA-256 it knows.

- `semantic/`: Xenova/multilingual-e5-small (int8). `onnx/model_quantized.onnx` is split in two parts (GitHub refuses files over 100 MB); the app joins them.
- `vosk-fa.tar.gz`: vosk-model-small-fa-0.42 (its `test/` folder left out).
- `vosk-en.tar.gz`: vosk-model-small-en-us-0.15, unchanged.
