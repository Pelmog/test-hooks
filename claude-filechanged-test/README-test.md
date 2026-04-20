# FileChanged Hook Experiment

## Setup

| Item | Location |
|------|----------|
| Hook settings | `.claude/settings.local.json` (project-local, not committed) |
| Watched files | `watched-manual.txt` and `watched-claude.txt` |
| Hook log | `hook-fired.log` (project root, created on first fire) |

## What the hook does

Each time a FileChanged event fires for either watched file, the hook appends a
timestamped JSON line to `hook-fired.log`. Example entry:

```json
{"time":"2026-04-15T10:00:00+00:00","event":"FileChanged","file":"watched-manual.txt"}
```

## How to test

### 1. Confirm hooks are loaded

Run `/hooks` inside Claude Code (from this directory) and verify two FileChanged
entries appear — one for `watched-manual.txt`, one for `watched-claude.txt`.

### 2. Test a manual/external edit

Outside Claude Code, edit `watched-manual.txt`:

```bash
echo "manual edit at $(date)" >> watched-manual.txt
```

Or open it in your editor, change something, and save.

Then return to Claude Code and ask it to inspect `hook-fired.log`.

### 3. Test a Claude-made edit

Ask Claude Code to edit `watched-claude.txt` (e.g., "append a line to
watched-claude.txt"). Then inspect `hook-fired.log` again.

### 4. Compare results

Check whether `hook-fired.log` has entries for one file, both, or neither.
This tells you whether FileChanged fires for external edits, Claude edits, or both.

## Expected outcomes

| Scenario | Possible result |
|----------|----------------|
| Manual edit triggers hook | FileChanged watches all filesystem changes |
| Only Claude edit triggers hook | FileChanged only watches Claude's own Write/Edit tools |
| Neither triggers hook | Hook is misconfigured or FileChanged requires different setup |
