# Module map

| File | Content |
| --- | --- |
| `onnxruntime/__init__.tg` | `Session`, `Tensor`, `IOInfo` |
| `onnxruntime/buffer.tg` | `Buffer` and element types |
| `onnxruntime/options.tg` | `SessionOptions` |
| `onnxruntime/_setup.tg` | builds OrtSessionOptions, execution providers |
| `onnxruntime/_native.tg` | `OrtError`, C strings, status check |
| `onnxruntime/_api.tg` | OrtApi (version 17) table positions and call shapes |
| `onnxruntime/piper.tg` | `PiperVoice` |
| `onnxruntime/windows/loader.tg` | loads the DLL |
| `onnxruntime/windows/files.tg` | reads the voice config |
| `tests/` | session and buffer tests (build their own models), Piper comparison, benchmarks |

No Tigr module dependencies.

## Sources

- ONNX Runtime C API (`onnxruntime_c_api.h`, MIT). No code is copied; the DLL is not distributed.
- The tensor names and order of a Piper voice follow `piper/voice.py` of piper-tts (GPL-3.0),
  used as the reference for comparison. No code is copied.
- Licence of this module: MIT OR Apache-2.0 (`LICENSE-MIT`, `LICENSE-APACHE`); see `LICENSE-UPSTREAM`.
