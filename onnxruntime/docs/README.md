# API

- [`onnxruntime`](#onnxruntime): any model
- [`onnxruntime.piper`](#onnxruntimepiper): a Piper voice
- [Notes](#notes)

## `onnxruntime`

```python
Session(dll_path, model_path, threads=0, options: SessionOptions | None = None)    # raises OrtError
    input_names, output_names: list[str]
    inputs, outputs: list[IOInfo]        # name, dtype (0: not a tensor), shape (-1: dynamic), dim_names
    providers: list[str]                 # appended providers, "CPU" last
    run(feeds: list[Tensor]) -> list[Tensor]
    run_buffers(feeds: list[Buffer]) -> list[Buffer]     # no copies; close() each output
    run_into(feeds: list[Buffer], outputs: list[Buffer]) # preallocated outputs, nothing allocated
    close()
available_providers(dll_path) -> list[str]
Tensor(name, dtype)       # shape, floats, ints; size()
float_tensor(name, shape, data), int64_tensor(name, shape, data)
OrtError(message)
```

Element types: `FLOAT32`, `FLOAT16`, `BFLOAT16`, `FLOAT64`, `INT8`, `INT16`, `INT32`, `INT64`, `UINT8`,
`UINT16`, `UINT32`, `UINT64`, `BOOL`; `dtype_size`, `dtype_name`, `is_float_type`. Strings, complex
numbers, sequences and maps are not supported.

### Buffer

A tensor in native memory: `Buffer(name, dtype, shape)`, zero filled.

| Member | Meaning |
| --- | --- |
| `data`, `count`, `nbytes`, `shape` | the memory, for `mem.read_*`, `mem.write_*`, `mem.copy`; keep `shape` |
| `set_floats(values, at=0)`, `get_floats(at=0, n=-1)` | floating-point types, converted |
| `set_ints(values, at=0)`, `get_ints(at=0, n=-1)` | integer and bool types |
| `copy_from(other)` | same type and size |
| `close()` | required: the memory is not reclaimed otherwise |

```python
from onnxruntime import Session, Buffer, FLOAT32

session: Session = Session("C:/ort/bin/onnxruntime.dll", "model.onnx")
x: Buffer = Buffer("x", FLOAT32, [1, 3])
y: Buffer = Buffer("y", FLOAT32, [1, 3])
feeds: list[Buffer] = []
feeds.append(x)
outputs: list[Buffer] = []
outputs.append(y)
for i in range(100):
    x.set_floats([1.0, 2.0, float(i)])
    session.run_into(feeds, outputs)
print(y.get_floats())
x.close()
y.close()
session.close()
```

### SessionOptions

Fields: `intra_threads`, `inter_threads`, `optimization` (`OPTIMIZE_NONE`, `_BASIC`, `_EXTENDED`,
`_ALL`), `parallel`, `cpu_arena`, `memory_pattern`, `log_severity`, `optimized_model_path`.
Methods: `add_config(key, value)`, `fix_dimension(name, value)`, `add_cuda(device=0, required=False)`,
`add_directml(device=0, required=False)`, `add_provider(name, keys, values, required=False)`.

A provider the DLL does not have is skipped unless `required`; `Session.providers` says what was
appended. CUDA and DirectML have not been run: only a CPU build was available.

`cpu_arena = False` gives the memory back after each run; on a Stable Diffusion 1.5 VAE decoder at
512x512 the peak went from 2.2 GB to 1.1 GB for about 10 % more time.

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
- Multi-speaker voices (input `sid`) are not supported by
  `PiperVoice`; use `Session`.
- ONNX Runtime's CPU arena keeps the memory of the largest input seen (see `cpu_arena`).
