# SigmaOS-anacron

Anacron-style missed-job scheduler on stamp files.

**Status:** Stable · shell · GPL-3.0-or-later

## Component Contract

- **Provides:** `scheduling`
- **Depends on:** none declared
- **Test evidence:** `bash -n clean; add/run lifecycle verified`

## Overview

Anacron-style missed-job scheduler for SigmaOS — runs cron-like jobs
that were missed while the machine was off, once per boot, guarded by
stamp files. Designed to be invoked by a systemd user service
(`Type=oneshot`) at boot.

- **Category:** System
- **Kind:** system_tool
- **Language:** Bash

## CLI

```
sigmaos-anacron list                  # jobs + schedule + last-run age
sigmaos-anacron add NAME PERIOD CMD   # add job (PERIOD: hourly|daily|weekly|monthly)
sigmaos-anacron run [NAME]            # run due jobs now (all, or one)
sigmaos-anacron stamp NAME            # mark job as just-run
sigmaos-anacron -h|--help
```

## Storage

- Jobs: `$SIGMAOS_ANACRON_DIR/jobs.d/*.job` — shell `NAME|PERIOD|CMD`
- Stamps: `$SIGMAOS_ANACRON_DIR/stamps/`
- `SIGMAOS_ANACRON_DIR` defaults to `~/.local/share/sigmaos/anacron`

Exit codes: `0` ok, `1` usage, `2` no jobs defined.

## Build & Test

```sh
bash -n sigmaos-anacron
./sigmaos-anacron --help
```

## What's next

- Regression-watch: keep parity audits green, respond to fleet issues, and document behavior changes in `wiki/`.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

- `sigmaos-doctor` — fleet health checks
- `sigmaos-perf-monitor` — live performance overview
- `sigmaos-cron` — cron expression validation + crontab management

## Links

- [Repository](https://github.com/AaryanSinghChauhan09/SigmaOS-anacron)
- [README](../README.md) · [AGENTS](../AGENTS.md) · [COMPONENT.toml](../COMPONENT.toml)
- [SigmaOS Fleet Registry](https://github.com/AaryanSinghChauhan09/SigmaOS)
- [SigmaOS Documentation](https://github.com/AaryanSinghChauhan09/SigmaOS/wiki)
