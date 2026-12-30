# tigr_onnxruntime

ONNX Runtime for Tigr over FFI, on the CPU, plus inference for a Piper voice. Windows x64.

- Several inputs and outputs, every fixed-size element type, dynamic shapes, model metadata.
- The path of `onnxruntime.dll` is given by the caller. Nothing is taken from `System32`.
- `Buffer`: tensors in native memory, passed without copies and reusable (`run_into`).
  `Tensor` (0.1.0) still works with Tigr lists.
- Session options (threads, graph optimisation, CPU arena) and execution providers.

Version 0.2.0 added `Buffer`, the other element types, metadata, options and providers; the 0.1.0 API is
unchanged.

The repository contains no DLL and no model: get `onnxruntime.dll` and a voice yourself.

## Install

```
daomai install tigr_onnxruntime
```

Tested with DaoMai 0.2.69 and ONNX Runtime 1.29.

## Quick start

```python
from onnxruntime.piper import PiperVoice

voice: PiperVoice = PiperVoice("C:/ort/bin/onnxruntime.dll", "C:/voices/vi_VN-vais1000-medium.onnx")
ids: list[int] = [1, 0, 2]     # phoneme ids from your text-to-phoneme step
samples: list[float] = voice.synthesize(ids, voice.noise_scale, voice.length_scale, voice.noise_w)
print(voice.sample_rate, len(samples))
voice.close()
```

See [the API documentation](onnxruntime/docs/README.md), and `tests/README.md` in the repository for
the tests.

## Licence

MIT OR Apache-2.0, at your option: `onnxruntime/LICENSE-MIT` and `onnxruntime/LICENSE-APACHE`.
ONNX Runtime, the models you load, Piper voices and their data sets have their own licences; see
`onnxruntime/LICENSE-UPSTREAM`.
