---
name: roam
description: Keep a laptop awake with the lid closed so a running agent is not interrupted, and turn it back off. Use when the user says "roam", "roam on", "roam off", "roam status", or asks to keep the machine awake with the lid closed. Currently supports macOS only.
---

# Roam — stay awake with the lid closed

Closing a laptop lid normally puts the machine to sleep, which stops any agent or long task mid-run. This skill toggles a system setting that prevents that sleep, so the user can close the lid and walk around while work continues.

The risk is forgetting to turn it off: a machine that never sleeps, closed in a bag, keeps running on battery and can get hot. So this skill always reports the real state after every change, and reminds the user to turn it off.

---

## Commands

| User says | Action |
|---|---|
| `roam` / `roam on` | Enable lid-closed awake mode, then report status |
| `roam off` | Disable it (normal sleep restored), then report status |
| `roam status` | Report current state only, change nothing |

After every `on` / `off`, **re-read the actual state** from the system. Never report a state you did not read back.

Detect the OS first (`uname -s`: `Darwin` = macOS). If the OS is not supported, say so and stop. Do not improvise an equivalent.

---

## macOS

### Commands

```sh
# on
sudo pmset -a disablesleep 1
# off
sudo pmset -a disablesleep 0
# status (read-only, no sudo)
pmset -g | grep SleepDisabled
```

- `-a` applies the setting to all power sources (battery and charger), per `pmset(1)`.
- `disablesleep` is **not documented** in `man pmset` and does not appear in System Settings. It exists in the `pmset` binary and its state shows as `SleepDisabled` in `pmset -g`. Being undocumented, Apple could change or remove it in any macOS release.

Agents usually run commands in a shell with no terminal, where `sudo` cannot ask for a password. Run the toggle as `sudo -n pmset -a disablesleep 1` (or `0`). `-n` fails right away instead of hanging, and still matches the sudoers rule below. If it fails with `sudo: a password is required`, do not retry. Offer the user two options:
- run it themselves in their own terminal (in Claude Code: type `! sudo pmset -a disablesleep 1` in the prompt), or
- install the password-free sudoers rule below.

### Reading status

- `SleepDisabled 1` → roam is **ON**
- `SleepDisabled 0` → roam is **OFF**
- No `SleepDisabled` line → treat as **OFF**, and say the line was absent (seen before the setting is first changed; afterwards the line stays, showing `0`)

To confirm lid-closed behaviour after a test, check the system power log: `pmset -g log | grep -i clamshell`. A lid-close sleep logs `Entering Sleep state due to 'Clamshell Sleep'`. With roam ON there should be no such entry while the lid was closed.

Report it in one line, e.g. `roam: ON — lid close will NOT sleep this Mac. Run "roam off" when done.`

### Why not `caffeinate`?

`caffeinate(8)` creates power assertions: `-i` prevents *idle* sleep, and `-s` prevents system sleep **only on AC power**. Its man page does not cover sleep triggered by closing the lid. Use `pmset disablesleep` for the lid-closed case. `caffeinate` is fine when the lid stays open.

### Password-free toggling (optional, user installs it)

`pmset` needs root to change settings. If the user wants the toggle without a password prompt, propose a sudoers rule limited to **exactly these two commands**. Do not install it yourself: show it and let the user install it.

```sh
sudo visudo -f /etc/sudoers.d/roam
```

Contents (replace `USERNAME` with the output of `whoami`):

```
USERNAME ALL=(root) NOPASSWD: /usr/bin/pmset -a disablesleep 1, /usr/bin/pmset -a disablesleep 0
```

Notes:
- With arguments listed, sudo only allows those exact argument lists. `sudo pmset` with any other arguments still asks for a password.
- `visudo` checks syntax before saving. Never edit sudoers files with a plain editor: a syntax error can lock the user out of `sudo`.
- The rule only takes effect if `/etc/sudoers` includes the `sudoers.d` directory. Check with `sudo grep includedir /etc/sudoers`.
- Call the commands exactly as written (`sudo pmset -a disablesleep 1`). Any variation will not match the rule.

### Status line indicator (Claude Code, optional)

Show roam's state permanently in the Claude Code status line, so a forgotten `roam on` is visible. The segment reads the **live** system state on every refresh, with no state file, so it stays correct even if the setting was changed outside the agent.

Segment to add to the user's status line script (the `statusLine.command` in `~/.claude/settings.json`):

```sh
# ---- roam (lid-closed awake) ----
roam_seg=""
if [ "$(uname -s)" = "Darwin" ]; then
  if pmset -g 2>/dev/null | grep -Eq 'SleepDisabled[[:space:]]+1'; then
    roam_seg="🚶 roam ON"
  else
    roam_seg="💤"
  fi
fi
# then print it, e.g.: [ -n "$roam_seg" ] && printf '  %s' "$roam_seg"
```

- `🚶 roam ON`: lid close will **not** sleep the Mac
- `💤`: normal sleep behaviour

Rules:
- **Ask before touching the status line.** Offer it once, the first time roam is enabled. Do not edit the script or `settings.json` without explicit consent.
- If a `statusLine.command` script exists, add the segment to it without changing anything else. If none exists, propose a minimal script containing only this segment, and register it in `settings.json`.
- The status line refreshes when the conversation updates, so the emoji may lag a moment behind a toggle. The `roam status` read-back is authoritative.
- Outside Claude Code, skip this section.

---

## Safety rules

- Never enable roam without being asked.
- After enabling, always remind the user to run `roam off` when done. Sleep stays disabled until it is turned off. [TBD: whether the setting survives a reboot has not been verified.]
- If the user mentions putting the laptop in a bag, or a long absence, suggest `roam off` or a cloud-hosted agent instead.
- If a command fails (wrong password, sudo refused), report the exact error and the unchanged status. Do not retry in a loop.

## Limits

- Battery still drains. This keeps the machine awake; it does not make long unattended runs on battery a good idea.
- For multi-hour work, a cloud or remote agent is a better fit than a closed laptop.
- Third-party apps (e.g. Amphetamine) offer similar behaviour if the user prefers a GUI.
