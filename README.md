# OpenClaw Runtime Fixes

Three upstream PRs for the OpenClaw core repo (https://github.com/openclaw/openclaw).

Generated from analysis of OpenClaw v2026.5.18 (50a2481).

## PRs

### 1. Event Loop Isolation — Worker Thread Pool for Model Calls
- **Branch:** `fix/event-loop-isolation`
- **Patch:** `pr1-event-loop-isolation.patch`
- Offloads LLM API fetch() calls to worker_threads to prevent event-loop starvation

### 2. Graduated Force-Close Drain for Gateway Restart
- **Branch:** `fix/graduated-force-close-drain`
- **Patch:** `pr2-graduated-force-close-drain.patch`
- Multi-phase shutdown cascade: graceful → soft abort → force close → hard kill

### 3. Configurable Discord REST API Timeout
- **Branch:** `fix/discord-api-timeout-config`
- **Patch:** `pr3-discord-api-timeout.patch`
- Adds channels.discord.apiTimeoutMs to config schema

## Applying

These patches apply against the OpenClaw source tree at commit `91754919`.
