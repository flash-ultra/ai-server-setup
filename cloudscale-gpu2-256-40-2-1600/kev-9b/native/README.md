# Native venv — release `kev-1.0`

No container: the project is a Python package and its own server. `uv` builds the
environment from the lock, and one dependency has to be added by hand afterwards.

| | |
|---|---|
| Source | `jaredpalmer/kev` release tarball `kev-1.0` |
| Python | 3.13 (the repo's `.python-version`; `requires-python = ">=3.12,<3.14"`) |
| torch | **2.8.0+cu128**, arch list `sm_70 … sm_100, sm_120` |
| Kernels | `flash-linear-attention` **0.5.2** — the fused DeltaNet kernels Qwen3.5 needs on CUDA |
| Weights | adapter and `Qwen/Qwen3.5-9B-Base` pulled on first start, 19 GB into `HF_HOME` |
| Start to ready | ~2 min once the weights are cached |

## Building it

```bash
curl -L -o kev-1.0.tar.gz https://api.github.com/repos/jaredpalmer/kev/tarball/kev-1.0
tar -xzf kev-1.0.tar.gz -C kev --strip-components=1
cd kev
uv sync --extra serve
uv pip install flash-linear-attention==0.5.2
```

**Never run `uv sync` again after that last line.** It is not in the lock, so a second
sync removes it and the DeltaNet layers fall back or fail. Start the server from the venv
directly rather than through `uv run`, which may re-sync.

`pip install kev` installs an unrelated package from PyPI. This project is not published
there.

## Serving it

```bash
cd kev
setsid env CUDA_VISIBLE_DEVICES=1 HF_HOME=/mnt/scratch/hf-cache \
  .venv/bin/python -m kev.serve --run jaredpalmer/kev-9b@v1.0 \
  --host 127.0.0.1 --port 8009 < /dev/null > serve.log 2>&1 &
```

## Pinned values

**`@v1.0` on the checkpoint.** Without a revision the `--run` argument tracks `main`,
which can change under you. The tag always loads the same weights.

**One card.** The model is 31 GB at full load and nothing here needs more; the second
card of this machine stays available. Multi-card serving needs a loader patch and costs
CUDA graphs, which allocate on one device.

**`setsid`, and readiness by a real request.** Two operational traps, both hit here:

- `nohup … &` is not enough. It ignores `SIGHUP`, but the child stays in the script's
  process group, so a Ctrl-C in that shell takes the server down with it. `setsid` puts
  it in its own group.
- **Release `kev-1.0` serves no `/health`.** Polling it returns 404 forever while the
  server sits there answering. Probe readiness by POSTing a real request to
  `/v1/systemone`.

**`127.0.0.1`.** The server binds locally and is open without authentication by default.
`--host 0.0.0.0` needs `KEV_API_KEY` set, which turns on bearer auth.
