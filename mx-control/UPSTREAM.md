# Upstream

`backend/` is a copy of the Python helper from
[omarchy-mxcontrol](https://github.com/zachwilke/omarchy-mxcontrol) by **Zach Wilke**,
which drives Logitech HID++ devices through Solaar's libraries. The hard part of this
plugin is that helper, and it is his. Local changes are listed below.

| | |
|---|---|
| Upstream | https://github.com/zachwilke/omarchy-mxcontrol |
| Copied at | `e62d761`, 2026-12-31 (after v1.6.0) |
| Licence | GPL-2.0-or-later, see `LICENSE` |
| Files | `mxctl.py`, `mxactions.py`, `mxpointer.py` |

SHA-256 of the copied files. `mxctl.py` differs from upstream by the changes below;
the other two are byte-identical:

```
b1cffe8de93b77f58c7f38729c9f195af57b223f1b1b368bb101f28f79d2f97d  backend/mxctl.py
6f14325f8710bb185adf19712d0acfb7dc2440ea58bbe8c793fcbdd02467a767  backend/mxactions.py
f22cb52bb21e399e40f13fd00f38f661252dd9759013d82b89e03277bfaa3157  backend/mxpointer.py
```

## What is new here

`backend/run` is not from upstream. It starts the helper, inside Solaar's Flatpak if Solaar
isn't installed on the system.

Everything outside `backend/`: the Noctalia service, bar widget and panel (`*.luau`),
the manifest and translations. The upstream QML/JS UI is not used.

## Local changes in `mxctl.py`

`reapply_saved()` writes the saved Solaar settings back when a device resets (power
switch, battery swap). The Solaar app does this on device activation; `serve` did not, so
without the app running a mouse fell back to its default DPI. `serve` checks every
`RESET_CHECK_SEC` through the HID++ ConfigChange cookie, which a reset clears. It skips
Solaar's "LED Control" switch (`rgb_control`, `led_control`): turning it on hands the
lighting to the host, which `serve` never paints, so a keyboard went dark after every
reconnect. Re-apply this change when copying a newer upstream `mxctl.py`.

`refresh_batteries()` skipped every device whose Solaar `online` flag was false and never
retried one whose battery read had failed. A keyboard that was asleep when `serve` first
read it (an MX Mechanical on Bolt does this) kept `battery: null` until the helper
restarted, because no kernel `hidpp_battery` node covers it either. Such a device is now
pinged and read again. The HID++ battery read also no longer runs every `HEARTBEAT_SEC`:
it runs when the reset check (which already pings every device) sees a device come back
online, and otherwise every `BATTERY_POLL_SEC` (10 min). Re-apply this change too.

A device that answers pings but whose battery is still unknown is retried every
`MISSING_BATTERY_RETRY_SEC` (30 s). If Solaar first probed it while it slept, its
cached feature table stays empty and `battery()` keeps returning `None` although the
device is awake; `refresh_batteries()` then rebuilds that table once and reads again.
Re-apply this change too.

The cached table can also hold a wrong index: an MX Mechanical had UNIFIED BATTERY cached
at the DEVICE FW VERSION index, so the firmware type byte read as 1%. Before each battery
read, `check_battery_index()` asks the device for the battery feature's index (one ROOT
request) and rebuilds the table if it differs. Re-apply this change too.

The battery changes come from version 0.2.6 in
[community-plugins#1826](https://github.com/noctalia-dev/community-plugins/pull/1826), by JanB97.

## Pending upstream backports

Drop each backport when the copied revision includes it.

- [#16](https://github.com/zachwilke/omarchy-mxcontrol/pull/16/commits/7432d3e12e769e028eb08e58825cef142df86678)
  by JonathanPitre retries missing settings after 2 seconds and treats a sleeping
  Lightspeed device as offline. Keep both timer constants and cap the wait passed
  to `actions.wait_timeout` at `RESET_CHECK_SEC` so reset checks still run.
- [#18](https://github.com/zachwilke/omarchy-mxcontrol/pull/18/commits/422a43b6f6a9b4af3963dc9c7675abf938b41cbe)
  by kitten-lily accepts Solaar's PRO names without a leading G.
- [#21](https://github.com/zachwilke/omarchy-mxcontrol/pull/21/commits/f8ff86960af56acd0041e5cf52c0ea529b417053)
  clears a stale offline warning after the device returns. Apply the same check
  after #16 retries discovery until the upstream retry path handles it.

## Kept on purpose

- The helper still uses `$XDG_RUNTIME_DIR/omarchy-mx/` and `~/.config/omarchy-mx/`, so
  profiles and actions saved with the Omarchy plugin carry over.
- Commands reach the helper as spool files (`cmd-*.json`) that the service writes
  directly, instead of `mxctl.py write-cmd` on stdin, because Noctalia's `runAsync`
  cannot feed stdin. The file format is the one `write-cmd` produces.

## Updating

Copy the three files from a newer upstream commit, re-apply the local changes and any
backports still missing from that commit, update the table and hashes above,
then re-check the `status.json` shape and command ops against `shared.luau`.
