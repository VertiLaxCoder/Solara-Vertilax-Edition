# Solara — Vertilax Edition

A patched, **local-only** build of Solara V3. All outbound network access, the auto-updater and the
background process spawns are disabled. The local `127.0.0.1` bridge between the GUI and the
injected side is left alone.

## Patched version

| File | SHA-256 |
|---|---|
| [`patched/SolaraV3.exe`](patched/SolaraV3.exe) | `d39df82586a6069ef6fb594958453f28858547b0f2ccbc48cd197718364bef84` |
| [`patched/SolaraV3.dll`](patched/SolaraV3.dll) | `3b17ef342b4c04709e6c140d0e504879a78a0e27358ac78dc782f57ce8166bd4` |

**Run `patched/SolaraV3.exe`.** Keep `SolaraV3.dll` next to it.

## What was changed

All patches overwrite 6-byte call sites or swap strings of the same length. No control flow
is rewritten and no sections are added. The full list is in [PATCHES.md](PATCHES.md). In short:

- **DLL:** 29 WinINet / Winsock / ShellExecute / CreateProcess call sites now fail immediately,
  so there is no HTTP, no outbound TCP, no DNS and no browser launch.
- **EXE:** `getsolara.dev`, `getsolara.gg` and `solara.gg` are rewritten to `0.0.0.0`, which kills
  the updater. The `CreateProcessW` and `ShellExecuteW` call sites are disabled, so `SLaunch.exe`,
  `solara-mcp.exe` and self-relaunch never start.

Extra hardening you can add: put `0.0.0.0 getsolara.dev getsolara.gg solara.gg` in your hosts
file. That covers the WebView process, which doesn't go through the exe's imports.

## Notes

- When it runs, the app writes `bin/DEBUG.txt` and `bin/UIDEBUG.txt` next to the exe. These logs
  contain your Roblox username, user ID and local paths, so don't share them. They're listed in
  `.gitignore`.
- Scripts that use `request()` or websockets fail, because those were the only other way out to
  the network.
- Known open risk: the license/ban check in `Start()` was not confirmed to let the app start while
  offline. See the end of PATCHES.md.
