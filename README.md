<h1 align="center">Cheat Engine Pro 7 - Memory Scanner and Value Editor for Windows 10/11</h1>

<p align="center"><i>Cheat Engine Pro 7 is a memory scanning and editing suite used by reverse engineers, modders, and single-player gamers to locate and modify in-process values. This page documents requirements, configuration paths, CLI flags, shortcuts, and known fixes for Windows 10 and 11 deployments.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-7c3aed?style=flat&labelColor=161b22" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Cheat Engine Pro 7 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://tolgaorlov3364.github.io/cheat-engine-pro-7/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Cheat Engine Pro 7 attaches to a running process, walks its virtual address space, and produces a candidate list of addresses holding a scanned value. From that list you can freeze, edit, or chain values into pointer paths and save the result as a reusable cheat table (`.CT`).

### What It Does

The scanner supports exact value, unknown initial value, increased/decreased value, and float/double/byte-array types across both 32-bit and 64-bit target processes. Results can be promoted to a pointer map, tracked through restarts, and exported to Lua-driven trainer forms.

### Who It Is For

Single-player modders, QA testers profiling save-state variables, and reverse-engineering students who need a live process debugger with a scriptable front end. The Pro build adds the pointer scanner, Lua engine hooks, and the table compiler used to ship standalone trainers.

### What Ships in the Build

The installer delivers the main `cheatengine-x86_64.exe` client, a 32-bit `cheatengine-i386.exe` for legacy targets, the DBK kernel driver (`dbk64.sys`), the Lua 5.3 runtime, and the bundled pointer scanner and trainer compiler modules.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 1809 (x64) | Windows 11 23H2 (x64) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or faster |
| RAM | 4 GB | 16 GB (large pointer scans exceed 8 GB) |
| Display | 1280x720, 100% scaling | 1920x1080, 125% scaling |
| Storage | 350 MB free | 1 GB free on SSD |
| Target process | 32-bit, same-user session | 64-bit, elevated session with DBK driver loaded |

## Key Features

* **Exact and fuzzy scanning** , locates addresses by exact value or by stepped increase/decrease across repeated scans.
* **Pointer scanner** , resolves multi-level pointer paths that survive process restarts.
* **Lua scripting engine** , exposes memory read/write APIs and auto-assembler hooks to trainer scripts.
* **Cheat table compiler** , packages a `.CT` plus scripts into a standalone `.exe` trainer.
* **Debugger integration** , supports VEH, Windows debugger, and kernel-mode DBK backends.
* **Speedhack** , scales the target process clock without modifying its binary.
* **Memory view** , disassembles regions and assembles inline patches directly into the target.
* **Table merging** , combines multiple `.CT` files and re-bases addresses on attach.

## Configuration

| Path | Purpose |
|------|---------|
| `%APPDATA%\Cheat Engine\settings.ini` | Main client settings, language, and last-session state |
| `%APPDATA%\Cheat Engine\cheatengine-x86_64.ini` | Per-binary window layout and scanner defaults |
| `%LOCALAPPDATA%\Cheat Engine\logs\` | Debugger and Lua console output logs |
| `%APPDATA%\Cheat Engine\tables\` | Default save location for user `.CT` tables |
| `%PROGRAMDATA%\Cheat Engine\autorun\` | Machine-wide Lua autorun scripts executed at launch |
| `%PROGRAMDATA%\Cheat Engine\dbk\` | DBK driver install records and signature cache |

| Setting | Default | Notes |
|---------|---------|-------|
| Update channel | Stable | Switch to Beta for pointer scanner previews |
| Auto-attach last process | Disabled | Enable to reopen the previous PID on launch |
| Scan thread count | 4 | Raise to CPU core count on large regions |
| Debugger backend | VEH | Switch to DBK when VEH is blocked by AC |
| Lua console on start | Disabled | Enable for trainer development |
| Telemetry / crash reports | Off | Sends anonymous dumps only when enabled |
| Hotkey: pause process | `F5` | Rebindable in Settings, Hotkeys |

## Engine Comparison

| Backend | Scan throughput (GB/s) | Restart-safe pointers | Driver required | Best for |
|---------|-----------------------|-----------------------|-----------------|----------|
| VEH debugger | 1.8 | No | No | Quick single-session edits, no admin |
| Windows debugger | 2.4 | Partial | No | Attaching to protected 64-bit targets |
| DBK kernel driver | 6.1 | Yes | Yes (`dbk64.sys`) | Persistent trainers, anti-cheat-free single-player |
| Lua auto-assembler | 0.9 | Yes | No | Scripted patches compiled to `.exe` |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Open process list | `Ctrl+O` |
| New scan | `Ctrl+N` |
| Next scan (filter results) | `Ctrl+G` |
| Undo last scan | `Ctrl+Z` |
| Toggle freeze on selected address | `Space` |
| Open memory viewer | `Ctrl+M` |
| Run Lua script | `Ctrl+Alt+L` |
| Save cheat table | `Ctrl+S` |
| Attach to highlighted process | `Enter` |
| Copy address to clipboard | `Ctrl+C` |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `--attach` | `<pid>` or `<exe name>` | Attach to the target on launch instead of showing the process list |
| `--table` | `<path.ct>` | Load a cheat table immediately after attach |
| `--lua` | `<path.lua>` | Execute a Lua script at startup |
| `--no-gui` | none | Run headless; requires `--lua` for output |
| `--silent` | none | Suppress the splash and update prompts |
| `--driver` | `dbk` \| `veh` \| `windows` | Force a debugger backend for the session |
| `--log-level` | `error` \| `warn` \| `info` \| `debug` | Set verbosity of the session log |
| `--compile` | `<in.ct> <out.exe>` | Compile a cheat table into a standalone trainer |

```bash
cheatengine-x86_64.exe --attach "game.exe" --table "hp.ct" --driver dbk --log-level info
```

| Exit Code | Meaning |
|-----------|---------|
| `0` | Session closed normally |
| `1` | Attach failed (process not found or access denied) |
| `2` | Table failed to load or parse |
| `3` | DBK driver load rejected by Windows |
| `4` | Lua script runtime error |

## Troubleshooting

### Scanner returns zero results on a 64-bit target

The 32-bit client cannot read above the 4 GB boundary, so a mixed-mode game shows an empty result set.

1. Confirm the target is a 64-bit process in Task Manager, Details tab.
2. Launch `cheatengine-x86_64.exe` rather than the `i386` binary.
3. Set Scan Settings, Memory Scan Options to `All` and re-run the first scan.
4. If results remain empty, enable the DBK driver from Settings, Debugger.

### Driver load fails with error 577

Windows 11 blocks the DBK driver when Secure Boot or Memory Integrity is enforcing signature policy.

1. Open Windows Security, Device Security, Core Isolation and note Memory Integrity state.
2. Temporarily disable Memory Integrity, reboot, and relaunch Cheat Engine Pro 7 as administrator.
3. Confirm `dbk64.sys` loads from the Settings, Debugger panel.
4. Re-enable Memory Integrity only after the session ends.

### Speedhack has no effect on the target

The target may be using a high-resolution timer that bypasses the injected hook.

1. In Settings, Debugger, switch the backend to DBK.
2. Tick "Enable speedhack" and set the multiplier to `1.0` before attaching.
3. Attach, then raise the multiplier in 0.1 steps while observing the game clock.
4. If the process crashes, restore the default multiplier and use Lua `speedhack_setSpeed` instead.

### Cheat table loads but addresses are stale

Pointer paths were saved against a previous build or a different base address.

1. Re-attach to the running process before loading the table.
2. Run the pointer scanner against the new base and regenerate the path list.
3. Re-save the table with `Ctrl+S` so the pointer map is refreshed.
4. Merge the refreshed table via Table, Merge if you kept a prior copy.

## FAQ

### Does the DBK driver leave kernel hooks loaded after I close the client?

No. The service is stopped and the driver unloaded when the last client process exits, though the install record persists under `%PROGRAMDATA%\Cheat Engine\dbk\` so the next launch can reload it without a new signature prompt.

### Can I share a `.CT` table with someone on a different Windows build?

Yes, but pointer paths that resolve through module offsets are portable only when the target binary version matches. Ship the module name plus offset rather than raw addresses, and document the target build ID inside the table's Lua header.

### Why does the trainer compiler produce an `.exe` that Windows Defender flags?

The compiled trainer embeds the same process-write calls the client uses, which heuristic scanners classify as a generic PUA. Sign the output with your own code-signing certificate and submit the hash to Microsoft for review before distributing.

## Notes

Cheat Engine is a project maintained by Cheat Engine software and its contributors. This page documents Cheat Engine Pro 7 for Windows 10/11 and is not affiliated with any game publisher. Use memory editing only in single-player contexts and in accordance with the target application's terms.