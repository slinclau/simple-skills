---
name: roam
description: Keep a laptop awake with the lid closed so a running agent is not interrupted, and turn it back off. Use when the user says "roam", "roam on", "roam off", "roam status", or asks to keep the machine awake with the lid closed. Supports macOS, Linux (systemd) and Windows.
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

Detect the OS first (`uname -s`: `Darwin` = macOS, `Linux` = Linux; `MINGW*`/`MSYS*`/`CYGWIN*`, or `$env:OS -eq 'Windows_NT'` in PowerShell = Windows). If the OS is not supported, say so and stop. Do not improvise an equivalent.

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

## Linux (systemd)

**Status: untested on hardware.** The mechanism below is checked against the systemd docs only. Tell the user so the first time they use it.

Requires systemd-logind (`systemd-inhibit` on `PATH`). If it is missing, say so and stop.

### How it works

roam holds a logind **inhibitor lock** on `handle-lid-switch`. While a low-level lock like this is held, logind takes no action when the lid closes, whatever the `HandleLidSwitch*=` settings and `LidSwitchIgnoreInhibited=` say (`logind.conf(5)`). The lock also covers `sleep`, which blocks idle suspend. No root is needed. The lock lives only as long as the process holding it, so it **ends by itself at logout or reboot**.

### Commands

```sh
# on: hold the lock in a detached process, in its own process group
setsid systemd-inhibit --what=handle-lid-switch:sleep --who=roam \
  --why="roam: stay awake with lid closed" --mode=block sleep infinity \
  >/dev/null 2>&1 < /dev/null &
echo $! > "${XDG_RUNTIME_DIR:-/tmp}/roam.pid"

# off: kill the whole process group (systemd-inhibit and its sleep child)
kill -- -"$(cat "${XDG_RUNTIME_DIR:-/tmp}/roam.pid")" && rm -f "${XDG_RUNTIME_DIR:-/tmp}/roam.pid"

# status (read-only)
systemd-inhibit --list --no-pager | grep -E '^ *roam .*handle-lid-switch'
```

- Before `on`, run `status`. If a roam lock already exists, don't start a second one.
- For `off`, if the pid file is missing but `status` still shows a roam lock, report it with the PID from the `--list` output and ask before killing anything.

### Reading status

- A line with `roam` and `handle-lid-switch` → roam is **ON**
- No such line → roam is **OFF**

### Desktop environments may own the lid

Some desktops (GNOME, KDE) handle the lid themselves, holding their own `handle-lid-switch` lock and deciding to suspend on their own. The NixOS wiki also reports a case where a user's `handle-lid-switch` inhibitor did not stop suspend. In those cases roam's lock may not be enough. [TBD: not tested on GNOME or KDE.] If a test shows the machine still suspends:

- On KDE, the lid action is under System Settings → Power Management.
- System-wide fallback (root, persistent, the user installs it): create `/etc/systemd/logind.conf.d/roam.conf` with

  ```ini
  [Login]
  HandleLidSwitch=ignore
  HandleLidSwitchExternalPower=ignore
  ```

  It stays in effect until the file is removed, so roam's status line and reminders matter even more. Rebooting is the safe way to apply it. Do not restart `systemd-logind` from a graphical session: that can end the session.

### polkit

Taking a `handle-lid-switch` lock is checked by polkit (`org.freedesktop.login1.inhibit-handle-lid-switch`). For an active local session it is normally allowed without a password [likely, not verified on all distros]. Check with `pkaction --verbose --action-id org.freedesktop.login1.inhibit-handle-lid-switch`. If `on` fails with an authorization error, report it and stop.

### Verifying after a test

`journalctl -b -u systemd-logind | grep -i lid` shows lid events. With roam ON there should be no suspend (for example `Suspending...`) right after `Lid closed.`

### Status line segment (Linux)

```sh
if [ "$(uname -s)" = "Linux" ] && command -v systemd-inhibit >/dev/null 2>&1; then
  if systemd-inhibit --list --no-pager 2>/dev/null | grep -Eq '^ *roam .*handle-lid-switch'; then
    printf '  🚶 roam ON'
  else
    printf '  💤'
  fi
fi
```

[TBD: how fast `systemd-inhibit --list` runs on each status line refresh has not been measured.]

---

## Windows

**Status: untested on hardware.** The commands below are checked against Microsoft's documentation only. Tell the user so the first time they use it.

### How it works

roam sets the power plan's **lid close action** (`SUB_BUTTONS` / `LIDACTION`) to `0` = *Do nothing*, for both plugged in (AC) and battery (DC). Microsoft documents the values as 0 Do nothing, 1 Sleep, 2 Hibernate, 3 Shut down. The previous values are saved first so that `off` can restore them.

⚠️ Unlike the Linux lock, this is a **persistent power plan setting**: it survives reboots until `off` restores it. Remind the user every time roam is enabled.

### Commands (PowerShell)

```powershell
$dir  = Join-Path $env:LOCALAPPDATA 'roam'
$prev = Join-Path $dir 'previous.txt'

# status (read-only): the last two hex values in the output are AC then DC.
# Labels are localized, so parse the 0x... values, not the text.
function Get-RoamLid {
  $hex = [regex]::Matches((powercfg /q SCHEME_CURRENT SUB_BUTTONS LIDACTION | Out-String), '0x[0-9a-fA-F]{8}')
  if ($hex.Count -lt 2) { throw 'Could not read LIDACTION from powercfg /q' }
  [pscustomobject]@{ AC = [Convert]::ToInt32($hex[$hex.Count-2].Value, 16)
                     DC = [Convert]::ToInt32($hex[$hex.Count-1].Value, 16) }
}

# on: save current values once, then set "Do nothing" for AC and DC
$cur = Get-RoamLid
if (-not (Test-Path $prev)) {
  New-Item -ItemType Directory -Force $dir | Out-Null
  "$($cur.AC) $($cur.DC)" | Set-Content $prev
}
powercfg /setacvalueindex SCHEME_CURRENT SUB_BUTTONS LIDACTION 0
powercfg /setdcvalueindex SCHEME_CURRENT SUB_BUTTONS LIDACTION 0
powercfg /setactive SCHEME_CURRENT

# off: restore saved values, then delete the save file
$ac, $dc = (Get-Content $prev).Split(' ')
powercfg /setacvalueindex SCHEME_CURRENT SUB_BUTTONS LIDACTION $ac
powercfg /setdcvalueindex SCHEME_CURRENT SUB_BUTTONS LIDACTION $dc
powercfg /setactive SCHEME_CURRENT
Remove-Item $prev
```

- `powercfg /setactive SCHEME_CURRENT` re-applies the plan so the new values take effect.
- If `off` runs with no save file, don't guess. Ask the user what the lid should do (Windows usually defaults to `1` = Sleep [likely]) and set it.
- Do not save over an existing save file. If `on` runs twice, the second save would record `0 0` and `off` could never restore the original.
- Agent shells on Windows are often Git Bash. Call these through `powershell -NoProfile -Command "…"` when needed.

### Reading status

- AC = 0 and DC = 0 → roam is **ON**
- Both non-zero → roam is **OFF**. Report the action, e.g. `1 = Sleep`
- Mixed → report it as is (e.g. "ON on battery only"). Do not round it to ON or OFF.

`SCHEME_CURRENT` is the active power plan. If the user switches plans, status follows the new plan, and the change made in the old one stays there.

### Open questions [TBD]

- Admin rights: changing the active plan normally works without elevation, but Group Policy can lock it. If `powercfg` returns an access error, report it and stop.
- Modern Standby (S0) laptops: whether *Do nothing* keeps the machine fully awake with the lid closed, or it still drops into low-power standby, is untested.
- `powercfg /q` output format (two `0x…` values, AC then DC) is checked against documentation and examples, not on a machine.

### Verifying after a test

`powercfg /systemsleepdiagnostics` or the System event log (source `Microsoft-Windows-Kernel-Power`) shows sleep transitions. With roam ON there should be no sleep entry while the lid was closed.

### Status line segment (Windows, Git Bash)

```sh
case "$(uname -s)" in MINGW*|MSYS*|CYGWIN*)
  hex=$(powercfg.exe /q SCHEME_CURRENT SUB_BUTTONS LIDACTION 2>/dev/null | grep -oE '0x[0-9a-fA-F]{8}' | tail -2 | tr '\n' ' ')
  if [ "$hex" = "0x00000000 0x00000000 " ]; then printf '  🚶 roam ON'; else printf '  💤'; fi ;;
esac
```

[TBD: `powercfg.exe` speed on each status line refresh has not been measured.]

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
