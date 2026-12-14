# Speech models for Verbatim

Model files that the Verbatim memorization app downloads once, on request, to
recognize spoken answers **on the device** (nothing is sent anywhere).

This repository holds no code. The files are attached to the releases.

## `v1`: English streaming speech model, ORT format

| File | Purpose |
|---|---|
| `encoder-epoch-99-avg-1-chunk-16-left-128.int8.ort` | encoder (int8) |
| `decoder-epoch-99-avg-1-chunk-16-left-128.int8.ort` | decoder (int8) |
| `joiner-epoch-99-avg-1-chunk-16-left-128.int8.ort` | joiner (int8) |
| `tokens.txt` | token list |

`SHA256SUMS` lists the checksums. The app checks every file against a pinned
size and SHA-256 and refuses a file that does not match.

### Origin and licence

These files are derived from
[`csukuangfj/sherpa-onnx-streaming-zipformer-en-2023-06-26`](https://huggingface.co/csukuangfj/sherpa-onnx-streaming-zipformer-en-2023-06-26)
on Hugging Face, an ONNX export for [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)
of a streaming Zipformer transducer trained with
[icefall](https://github.com/k2-fsa/icefall) on LibriSpeech. The model card
declares the licence **Apache-2.0**; the full text is in `LICENSE`.

**Changes made:** the three int8 ONNX files were converted to the ONNX Runtime
(ORT) format with `onnxruntime` 1.28.0 (`convert_onnx_models_to_ort`,
optimization style `Fixed`, target platform `arm`). Only the file format
changed, to make the model load faster on ARM phones. `tokens.txt` is
unchanged. The files are meant for ARM devices and are not intended for other
platforms.

The authors of the model and of sherpa-onnx and icefall are not affiliated
with this project and do not endorse it. The model is provided "as is", with
no warranty (see `LICENSE`).
