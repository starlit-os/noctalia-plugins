# Upstream

`backend/` is a copy of the Python helper from
[omarchy-mxcontrol](https://github.com/zachwilke/omarchy-mxcontrol) by **Zach Wilke**,
which drives Logitech HID++ devices through Solaar's libraries. The hard part of this
plugin is that helper, and it is his. Local changes are listed below.

| | |
|---|---|
| Upstream | https://github.com/zachwilke/omarchy-mxcontrol |
| Copied at | `0968d77`, 2026-09-08 (v1.6.0) |
| Licence | GPL-2.0-or-later, see `LICENSE` |
| Files | `mxctl.py`, `mxactions.py`, `mxpointer.py` |

SHA-256 of the copied files. `mxctl.py` differs from upstream by the changes below;
the other two are byte-identical:

```
35adfb54bda0ccb4a97e33a73e4494bfd0c5500d9fe8941d8473cf46e64d6bba  backend/mxctl.py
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

`prune_dead()` checks that a receiver or device is still open on the node at its path. It
used to check only that the path exists. A receiver that is plugged back in can get a
hidraw number the old one had, so the old one was kept, and it shared a file descriptor
number with the new one: devices were listed twice, offline and without settings, until
the helper restarted. Re-apply this one too.

`refresh_one_device()` keeps other devices that have no settings yet. It dropped them, so
when a mouse came back before a sleeping keyboard, the keyboard was never read again and
stayed without settings until a refresh. Re-apply this one too. `tests/replug_test.py`
covers both.

## Pending upstream backports

The base stays at `0968d77`. Drop each backport when the copied revision includes it.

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
