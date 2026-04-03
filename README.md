# continue-claude

A small local CLI that watches a specific `tmux` pane running Claude Code, detects rate-limit messages, waits until the reset time plus a configurable margin, then sends `continue`.

This tool is intentionally minimal:

- You choose the `tmux` pane manually
- It checks immediately, then scans once per minute by default until a rate-limit message appears
- Once the reset time is detected, it stops polling and sleeps until the planned send time
- It can dry-run to show the detected reset and planned send time without sending anything

## Reference

This tool was written as a simplified standalone version inspired by the [`claude-auto-retry`](https://github.com/cheapestinference/claude-auto-retry) project. The original project handles shell wrapping, transparent `tmux` session creation, logging, configuration, and more. `continue-claude` keeps only the local single-pane monitoring workflow.

## Requirements

- Node.js 18+
- `tmux`
- Claude Code already running inside a `tmux` pane

## Install

### Option 1: local link

```bash
npm link
```

### Option 2: copy the executable

```bash
cp bin/continue-claude ~/.local/bin/continue-claude
chmod +x ~/.local/bin/continue-claude
```

Make sure `~/.local/bin` is in your `PATH`.

## Usage

List panes first:

```bash
continue-claude --list-panes
```

Dry run:

```bash
continue-claude %6 --margin 300 --dry-run
```

Actual send:

```bash
continue-claude %6 --margin 300
```

## Options

- `<pane-id>`: target pane, such as `%6`
- `--list-panes`: print `tmux` pane information and exit
- `--scan <seconds>`: scan interval before a rate-limit message is found, default `60`
- `--margin <seconds>`: extra delay after the parsed reset time, default `60`
- `--message <text>`: text to send back to Claude, default `continue`
- `--dry-run`: print the planned send time and exit without sending

## How It Works

1. Verify the target pane exists
2. Capture recent pane output with `tmux capture-pane`
3. Detect common Claude rate-limit messages such as `You've hit your limit · resets 8pm`
4. Parse either an absolute reset time or a relative wait message
5. Wait until `reset time + margin`
6. Send `continue` with `tmux send-keys`

## Notes

- The pane must remain alive until the send time
- Timezone suffixes in the captured Claude message are not parsed in this minimal version; it uses the local machine timezone
- The tool exits after either a dry run or one actual send
