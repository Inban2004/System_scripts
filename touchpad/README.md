# touchpad

Turn the laptop touchpad on, off or toggle it from the terminal, and optionally keep it switched on
after every login and wake from sleep.

**Why:** after sleep or a shutdown the touchpad sometimes comes back **off**, and turning it back on
meant hunting for the keyboard shortcut.

## Quick reference

| Command | What it does |
|---------|--------------|
| `touchpad` | Toggle on ↔ off (with a desktop notification) |
| `touchpad on` / `touchpad off` | Switch it on / off |
| `touchpad status` | Name, on/off, and whether auto mode is set up |
| `touchpad auto on` | Install a small user service that turns it back on at login and after every wake |
| `touchpad auto off` | Remove that service |
| `touchpad auto` | Show whether auto mode is running |

## How it works

- On KDE Wayland, KWin owns the input devices. The script asks KWin over D-Bus (`busctl --user`)
  for the device whose `touchpad` property is `true`, then sets its `enabled` property.
  This is the same switch as the touchpad shortcut / System Settings, so **no sudo** is needed,
  and KDE remembers the choice.
- The device number (`event7`, ...) **changes between boots**, so it is looked up on every run.
- `auto on` writes `~/.config/systemd/user/touchpad-keepon.service`, which runs `touchpad watch`:
  it switches the touchpad on at login, then listens to logind's `PrepareForSleep(false)` signal
  (sent on wake) and switches it on again. Logs: `journalctl --user -u touchpad-keepon`.

## Gotchas

- Only works in a **KDE Wayland** session (it needs KWin's D-Bus API).
- If `touchpad status` says **on** but the pointer still doesn't move, the touchpad was switched off
  below KDE (a firmware/hardware toggle, or the driver didn't wake up). Then try the laptop's own
  touchpad key, or a reboot.
- With `auto on`, turning the touchpad off on purpose only lasts until the next wake or login.
