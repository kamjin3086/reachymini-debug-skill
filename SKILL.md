---
name: reachymini-debug
description: End-to-end troubleshooting workflow for Reachy Mini Control desktop client, daemon, Conversation app, and robot-side connectivity. Use this when users report no response, freezes, crashes, audio/video issues, app startup failures, or intermittent disconnections.
---

# Reachy Mini Debug Skill

This skill provides a practical, repeatable workflow to diagnose Reachy Mini issues across:

- Reachy Mini Control desktop app
- Daemon lifecycle and API health
- Installed sub-apps (especially conversation app)
- Realtime speech pipeline (local capture -> websocket -> model response)
- Robot command path and media stack

## When To Use This Skill

Use this skill when users report any of the following:

- Client freezes, stutters, or crashes
- Conversation app starts but does not react to speech
- Remote backend shows only "client connected" with no further events
- Frequent app restarts or startup failures
- Audio/video lag, dropped frames, or robotic movement disconnects
- Intermittent "Lost connection with the server"

## Core Principle

Always classify failures by layer first. Do not jump to code changes before proving where the chain breaks.

## Layered Failure Model

1. UI Layer: Desktop app responsiveness and polling loops
2. Daemon Layer: FastAPI daemon health and endpoint availability
3. App Layer: Sub-app process state (running/starting/exited)
4. Media Layer: Mic/camera pipelines, dropped samples, backpressure
5. Realtime Layer: WebSocket handshake, session init/update, speech/response events
6. Robot Control Layer: command delivery (`set_target`, wake/sleep, motors)

## Standard Triage Flow

### 1) Snapshot Current Health

Run:

```bash
curl -sS http://127.0.0.1:8000/api/apps/current-app-status
curl -sS http://127.0.0.1:8000/api/daemon/status
curl -sS http://127.0.0.1:8000/api/media/status
curl -sS http://127.0.0.1:8000/api/volume/microphone/current
curl -sS http://127.0.0.1:8000/api/volume/current
```

Interpretation:

- App `running` + no speech events: usually input/media/realtime ingress issue
- `backend_status.ready=false`: robot backend not fully ready (can amplify instability)
- Media unavailable/released: media chain issue before app logic

### 2) Inspect Main Log (macOS)

```bash
LOG="$HOME/Library/Logs/com.pollen-robotics.reachy-mini/Reachy Mini Control.log"
tail -n 400 "$LOG"
```

Key signatures:

- Audio pressure:
  - `Can't record audio fast enough`
  - `Dropped N samples`
- Realtime lifecycle:
  - `Using direct Hugging Face realtime endpoint ...`
  - `Realtime session initialized ...`
  - `Realtime session updated successfully`
- Speech chain:
  - `speech_started`
  - `speech_stopped`
  - `response.created`
  - `response.done`
- Control degradation:
  - `Failed to set robot target: Lost connection with the server`

### 3) Verify Remote Endpoint Baseline

For websocket endpoints, HTTP probe should return `426 Upgrade Required` (expected):

```bash
curl -sS -i --max-time 5 http://<host>:<port>/v1/realtime | head -n 20
```

If 426 appears, port/path is generally reachable and waiting for websocket upgrade.

### 4) Event-Chain Diagnosis (Single Utterance)

Goal: determine first missing event in this chain:

1. `speech_started`
2. `speech_stopped`
3. `response.created`
4. `output_audio.delta`
5. `response.done`

If chain stops before step 1:

- Mic capture/VAD/input path problem

If chain reaches step 2 but no step 3:

- Remote processing/protocol mismatch or request formatting issue

If chain reaches step 3 but no output audio:

- TTS/output stream/render path issue

### 5) Stabilization Actions (Low Risk)

Perform in order:

1. Restart current app:

```bash
curl -sS -X POST http://127.0.0.1:8000/api/apps/restart-current-app
```

2. If unresolved, restart daemon then app:

```bash
curl -sS -X POST http://127.0.0.1:8000/api/daemon/restart
curl -sS -X POST http://127.0.0.1:8000/api/apps/restart-current-app
```

3. Re-test with minimal load:

- No heavy camera interactions
- No extra background audio apps
- One short fixed phrase

### 6) Resource Pressure Check

```bash
ps -Ao pid,ppid,%cpu,%mem,etime,command | grep -Ei "reachy_mini|conversation_app|uvicorn|gst|webrtc" | grep -v grep | sort -k3 -nr | head -n 30
```

If daemon/app CPU remains very high while logs show repeated audio drops, prioritize media load reduction and process restart before deeper protocol debugging.

## Known Benign vs Critical Errors

Benign/noise (usually not root cause for no speech response):

- `Exception in ASGI application` with `CancelledError` caused by app-store list timeout (`list_available_apps`)

Critical for speech issues:

- Sustained `Can't record audio fast enough` + `Dropped N samples`
- Missing speech chain events despite successful session init
- `Failed to set robot target: Lost connection with the server`

## Data Collection Checklist (For Escalation)

Collect all of the following before escalation:

1. `current-app-status`, `daemon/status`, `media/status` outputs
2. Last 400-800 lines of main log
3. Exact test timestamp and utterance phrase
4. Whether `speech_started/stopped` appeared
5. Whether `response.created/done` appeared
6. CPU snapshot of daemon and app processes
7. Remote endpoint/path used (`ws://.../v1/realtime`)

## Official Diagnostics Shortcut

In Reachy Mini Control desktop app:

- macOS: `Cmd+Shift+D`
- Windows/Linux: `Ctrl+Shift+D`

This exports a diagnostic bundle with frontend/daemon/app logs and system metadata.

## Escalation Guidance

Escalate with clear classification:

- "Ingress blocked": session initialized, no `speech_started`
- "Remote processing blocked": `speech_stopped` exists, no `response.created`
- "Output blocked": `response.created` exists, no audio/output events
- "Control backend unstable": repeated `Lost connection with the server`

Include concrete timestamps and log snippets for each claim.

## Communication Rules

When reporting findings to users:

- Lead with one-sentence root-cause hypothesis
- Provide 3-5 strongest log-based evidences
- Distinguish confirmed facts vs assumptions
- End with one immediate next action and one fallback action

## Local App Development (Editable Install)

When iterating on a forked or local sub-app (e.g. `reachy_mini_conversation_app`) — patching VAD thresholds, prompt text, error messages, log lines — install it with `pip install -e .` (editable / development mode) into the **same Python interpreter** the daemon launches. Any source edit you save in the clone is picked up live; no reinstall, and in most cases no daemon restart either.

```bash
git clone https://github.com/kamjin3086/reachy_mini_conversation_app.git
cd reachy_mini_conversation_app
pip install -e .
# Edit a file, save it — the running app picks up the change on next call.
```

Why this matters during debug:

- **Saves minutes per change** — a regular `pip install` of the same package will shadow the control-app's installed copy on next import, but it also forces a full reinstall each loop. `-e` is essentially free.
- **Same Python env is required** — verify with `which python3` and confirm it matches Reachy Mini Control's "App Python path" in settings. If they differ, `-e` will install into the wrong environment and your edits will silently have no effect.
- **Some changes still need a restart** — top-level imports, daemon hooks, anything loaded at app start. Plan edits in batches and restart once per batch.

If you don't use `-e` you'll reinstall after every save — the slowest possible debug loop.
