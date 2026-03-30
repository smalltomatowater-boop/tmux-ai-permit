# tmux-ai-permit

Auto-approve AI coding tool permission prompts in tmux panes.

Watches all tmux panes and automatically sends approval keystrokes when it detects permission prompts from AI tools like **Claude Code** (verified) and **Codex** (experimental).

## How it works

- Scans every tmux pane every second
- Detects prompts like "Do you want to proceed?" or "Yes, allow all"
- Sends `1` + Enter to approve automatically
- 10-second cooldown per pane to avoid double-sending

## Requirements

- macOS (uses launchd for auto-start)
- tmux
- zsh

## Installation

1. Clone the repo:
   ```sh
   git clone https://github.com/smalltomatowater-boop/tmux-ai-permit.git
   cd tmux-ai-permit
   ```

2. Place the scripts somewhere in your PATH:
   ```sh
   cp tmux-ai-permit ~/bin/
   cp watcher-ctl ~/bin/
   chmod +x ~/bin/tmux-ai-permit ~/bin/watcher-ctl
   ```

3. Set up the LaunchAgent for auto-start on login:
   ```sh
   cp com.taku.tmux-ai-permit.plist.example ~/Library/LaunchAgents/com.yourname.tmux-ai-permit.plist
   ```

4. Edit the plist — replace `com.yourname` and `/path/to/tmux-ai-permit` with your actual values.

5. Load it:
   ```sh
   launchctl load ~/Library/LaunchAgents/com.yourname.tmux-ai-permit.plist
   ```

## Usage

Use `watcher-ctl` to manage the daemon (update the `LABEL` and `PLIST` paths inside the script to match your setup):

```sh
watcher-ctl status    # show running status
watcher-ctl stop      # stop the watcher
watcher-ctl start     # start the watcher
watcher-ctl restart   # restart the watcher
watcher-ctl log       # tail the log in real time
```

## Configuration

All settings can be overridden via environment variables:

| Variable | Default | Description |
|---|---|---|
| `TMUX_BIN` | `/opt/homebrew/bin/tmux` | Path to tmux binary |
| `LOG` | `/tmp/tmux-ai-permit.log` | Log file path |
| `SCAN_INTERVAL` | `1` | Seconds between scans |
| `COOLDOWN_SECONDS` | `10` | Cooldown per pane after sending |
| `CAPTURE_LINES` | `20` | Lines to capture from each pane |

## Supported tools

| Tool | Status |
|---|---|
| Claude Code | Verified |
| OpenAI Codex | Experimental |

## Notes

- Only works for AI tools running inside tmux sessions
- Scans all tmux sockets under `/tmp/tmux-<uid>/`
- macOS only (uses launchd + zsh glob qualifiers)
