# Module map

| File | Content |
| --- | --- |
| `onnxruntime/__init__.tg` | `Session`, `Tensor`, `OrtError` |
| `onnxruntime/_api.tg` | OrtApi (version 17) table positions and call shapes |
| `onnxruntime/piper.tg` | `PiperVoice` |
| `onnxruntime/windows/loader.tg` | loads the DLL |
| `onnxruntime/windows/files.tg` | reads the voice config |
| `tests/` | session test (builds its own model), Piper comparison and memory test |

No Tigr module dependencies.

## Sources

- ONNX Runtime C API (`onnxruntime_c_api.h`, MIT). No code is copied; the DLL is not distributed.
- The tensor names and order of a Piper voice follow `piper/voice.py` of piper-tts (GPL-3.0),
  used as the reference for comparison. No code is copied.
- Licence of this module: MIT OR Apache-2.0 (`LICENSE-MIT`, `LICENSE-APACHE`); see `LICENSE-UPSTREAM`.
