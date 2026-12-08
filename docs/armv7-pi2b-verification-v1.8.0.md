# Raspberry Pi 2B verification: published pi 1.8.0

Date: 2026-12-08. Board: Raspberry Pi 2 Model B, `armv7l`, Raspbian 13 (trixie), Node v22.23.2, npm 10.9.8; no `sudo`.

## Installer acceptance (in place on the board)

Unlike the v1.5.2 record, this run **upgraded the board's global install** from the previously verified
1.5.0 to `@earendil-works/pi-coding-agent@1.8.0` — that is the point of the version update:

```bash
HOST=pi2@<board> PI_PKG='@earendil-works/pi-coding-agent@1.8.0' scripts/pi2-armv7/pi2-pi-agent.sh all
```

- Installer result: **11/11 acceptance checks passed**; `scripts/pi2-armv7/pi2-pi-agent.sh verify` independently accepted the captured log.
- `pi --version` → `1.8.0`; `pi --help` succeeded; Node's built-in `node:sqlite` loaded.
- No `linux-arm` (ARMv7) native prebuild was present; the CLI starts on the JS path.
- Measured by the installer: `pi --version` startup **4.79 s**; Node baseline RSS **39 MiB**; Node installation **187 MB**; pi package **171 MB**; board disk free after the run **816 MB**.
- The board's existing user files were not touched apart from the pi install in `~/.local`.

PC-side checks: `scripts/pi2-armv7/selftest.sh` passed **13/13**, and `bash -n` passed for all three ARMv7 shell scripts.

## Local model requests

Isolated from the board's own `~/.pi` via `--agent-dir /tmp/pi18-agent`, with a static
OpenAI-compatible provider (`baseUrl` `http://127.0.0.1:8080/v1`, `api` `openai-completions`,
`contextWindow` 8192, `maxTokens` 512) against the board's loopback llama.cpp server (Qwen2.5-0.5B Q4,
8K context, alias `pi2-local`). `--no-tools --no-session --mode json`, two requests:

- cold: **139 s**, `rc=0`, `stopReason: stop`, text `OK`, usage input 380 / output 2.
- warm: **10 s**, `rc=0`, `stopReason: stop`, text `OK`, usage input 1 / output 2.

These verify the local request/response path only — not tool execution, source builds, gateway behavior,
or model answer quality. The temporary `--agent-dir` was removed afterwards.

## Scope

This validates the published npm package and the installer path on Pi 2B, and it leaves the board on
1.8.0 (the v1.5.2 record deliberately left the global install at 1.5.0). It is not a source-build test.
No tool call was made.
