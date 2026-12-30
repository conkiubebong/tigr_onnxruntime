# Tests

`<repo>` is the folder of the repository (or a copy of it).

```
daomai run --path <repo> --mem-stats tests/test_session.tg <onnxruntime.dll> <work dir>
daomai run --path <repo> --mem-stats tests/test_piper.tg <onnxruntime.dll> <voice.onnx> <reference dir> 300 1e-4
```

`test_link_win32.tg` checks that the module builds together with `tigr_win32`:

```
daomai run --path <repo> --path <tigr_win32> tests/test_link_win32.tg <any small UTF-8 file>
```

`test_buffer.tg` (same arguments as `test_session.tg`) covers buffers, element types, options and
providers. `bench_list.tg` and `bench_buffers.tg` time a one-input model (see their headers).

`test_session.tg` needs only the DLL. `test_piper.tg` compares with the original Python `piper`
package: `<reference dir>` holds `ids.txt` (phoneme ids separated by spaces) and `samples.txt` (one
float per line), made once with

```python
cfg = SynthesisConfig(noise_scale=0.0, noise_w_scale=0.0, length_scale=1.0)   # repeatable
voice = PiperVoice.load(model)
ids = voice.phonemes_to_ids([p for s in voice.phonemize(text) for p in s])
audio = voice.phoneme_ids_to_audio(ids, cfg)
open("ids.txt", "w").write(" ".join(map(str, ids)))
open("samples.txt", "w").write("\n".join(repr(float(v)) for v in audio))
```
