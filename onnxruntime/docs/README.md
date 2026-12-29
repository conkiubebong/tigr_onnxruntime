# API

- [`onnxruntime`](#onnxruntime): any model
- [`onnxruntime.piper`](#onnxruntimepiper): a Piper voice
- [Notes](#notes)

## `onnxruntime`

```python
Session(dll_path: str, model_path: str, threads: int = 0)     # raises OrtError
    input_names: list[str]
    output_names: list[str]
    run(feeds: list[Tensor]) -> list[Tensor]                  # feeds matched by name
    close()
Tensor(name: str, dtype: int)     # fields: name, dtype, shape, floats, ints; size()
float_tensor(name: str, shape: list[int], data: list[float]) -> Tensor
int64_tensor(name: str, shape: list[int], data: list[int]) -> Tensor
FLOAT32, INT64
OrtError(message)
```

```python
from onnxruntime import Session, Tensor, float_tensor

session: Session = Session("C:/ort/bin/onnxruntime.dll", "model.onnx")
feeds: list[Tensor] = []
feeds.append(float_tensor("x", [1, 3], [1.0, 2.0, 3.0]))
outputs: list[Tensor] = session.run(feeds)
print(outputs[0].name, outputs[0].shape, outputs[0].floats)
session.close()
```

## `onnxruntime.piper`

```python
PiperVoice(dll_path: str, model_path: str, config_path: str = "", threads: int = 0)
    sample_rate: int
    noise_scale: float; length_scale: float; noise_w: float      # from the voice config
    synthesize(ids: list[int], noise_scale: float, length_scale: float, noise_w: float) -> list[float]
    close()
```

`synthesize` returns the raw model audio (mono, float32 values) for one sentence. The Python `piper`
package by default also divides by the peak (`normalize_audio`) and clips to [-1, 1]; do that in the
application if the loudness should match it.

## Notes

- `dll_path` must be absolute. Its dependencies are loaded from the same folder. The DLL stays loaded
  until the process ends.
- A session is for one thread at a time.
- Only `float32` and `int64` tensors. Multi-speaker voices (input `sid`) are not supported by
  `PiperVoice`; use `Session`.
- ONNX Runtime's CPU arena keeps the memory of the largest input seen.
