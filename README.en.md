[中文](README.md) · **English** · [日本語](README.ja.md)

# eraDSH

**Lets the AI inside DeepSeek Harness actually read and click through** an Emuera / Era game.

No guessing at coordinates from screenshots, and no simulated keystrokes: the bridge reads the engine's display buffer, its real buttons, and its input requests directly, then hands the action back to the engine to execute itself.

The plugin title and description follow your DSH interface language (简体中文 / English / 日本語). This repository keeps three READMEs: [中文](README.md), [English](README.en.md), and [日本語](README.ja.md).

## What it does

| Capability | Details |
| --- | --- |
| Observe | Narration text, currently clickable buttons, the input type (number / text / Enter), and a client-area screenshot |
| Act | Press a button, fill a value, press Enter; every step carries an observation ID, so actions against an old screen are rejected |
| Auto-advance | `advance` presses Enter through the narration and stops immediately, with a stated reason, at the first decision |
| Context economy | Loading-log filtering, folding of decoration lines and repeats, incremental observations, and a line cursor — a screen costing tens of KB drops to a few KB, and a real duel screen saves half again |
| Multiple engines | .NET Framework Emuera, plus .NET 8 single-file builds such as Emuera.NET / Lazyloading EE |
| Two runtime modes | In place (nothing is copied for asset-heavy games) or an isolated copy (your real saves are never touched) |
| Available everywhere | `era_bridge` and both skills are Host-scoped: standard mode, Era mode, and any custom preset can call them without switching presets |
| Bundled skills | `era-bridge` (the play and tool manual) and `era-dev` (the development manual for this repo), loaded on demand and costing one line in the catalog |
| Presets | **Era mode**: play manual plus an autonomous-play protocol; **Era dev mode**: every standard-mode tool plus the development manual, for changing this plugin |

## Presets

| Preset | Best for | Toolset |
| --- | --- | --- |
| Era mode (`era`) | Playing a game: observe, click, play autonomously | The full play manual embedded in the persona, with a lean toolset (no web search, subagents, or plugin market) |
| Era dev mode (`era-dev`) | Developing and debugging this plugin: edit scripts, build the bridge, run regressions | The same plugin list as standard mode, plus a development persona |

Neither preset mounts `era_bridge`: the tool and the skills are registered by a Host-scoped plugin, so every preset shares one copy. A preset only decides the width of the persona and the tool list.

## Requirements

| Item | Requirement |
| --- | --- |
| Operating system | Windows (both Emuera and the bridge are Windows x86 or x64) |
| Runtime | .NET Framework 4 (ships with Windows 10/11) |
| Script host | Windows PowerShell 5.1 |
| .NET 8 Desktop Runtime | Only when the game uses a .NET 8 engine |
| .NET SDK | Only for the first build of the .NET 8 adapter; the compiled DLL is reused afterwards |
| DSH | Only when you use this as a plugin |

No network access and no npm dependencies are needed, and a .NET Framework engine runs without the SDK.

## Installation

> `dsh plugin` requires `--profile <name>`; without it the command fails with `required option '--profile <name>' not specified`. The commands below use `web`; the name is the value of `DSH_PROFILE` (run `$env:DSH_PROFILE` in a DSH session to check).

### As a DSH plugin (from GitHub)

```powershell
dsh plugin --profile web add github:ChaosKo/eraDSH
```

Restart `dsh web` afterwards. At startup DSH registers any dependency that declares `dsh.bundle` as a bundle of the profile (you can also confirm in the Web UI that it is enabled).

Upgrade to a newer version:

```powershell
dsh plugin --profile web remove dsh-era-bridge
dsh plugin --profile web add github:ChaosKo/eraDSH
```

### Local development

```powershell
dsh plugin --profile web add C:\path\to\eraDSH
```

After a linked install, script changes are picked up by the next call; Host modules such as the [tool entry](<index.js>) need a reload (replacing the installed module usually means restarting `dsh web`; the install result is what counts). After you change the [Core hook source](<bridge/net8/EraBridgeHook/StartupHook.cs>), the next build verifies the source marker and recompiles automatically; do not reuse a game instance that already started and loaded the old DLL. Verify a new revision of the Era presets in a new session — existing sessions do not switch over.

### Without the plugin

The PowerShell clients in `scripts/` work standalone, which suits manual debugging and scripted tests.

## Quick start

First tell it where the game is (once; you can omit it afterwards):

```text
era_bridge({ action: "build", gameRoot: "D:/Games/SomeEraGame" })
era_bridge({ action: "open" })                 # returns a launch receipt only, without waiting for IPC or the first screen
era_bridge({ action: "observe" })              # keep observing with a bounded call while pending=true
era_bridge({ action: "observe" })              # wait for canAct=true, then read the text and buttons
era_bridge({ action: "act", kind: "choose", choiceId: "<button id>", observationId: "<observationId of an actionable observation>" })
era_bridge({ action: "advance", maxSteps: 20 })   # presses Enter through the narration and stops at a decision
era_bridge({ action: "close" })
```

After `build`, `sessionFile` may be omitted — the tool remembers the most recent session. For reads that spend less context:

```text
era_bridge({ action: "observe", sinceObservationId: "<previous observationId>" })  # delta only
era_bridge({ action: "observe", sinceCursor: 120 })                             # read from line 120 onward
```

`ok=true` or `attached=true` does not mean input is possible; wait for `canAct=true`. An ordinary redraw does not invalidate the decision credential, but an input request that has been consumed or superseded is rejected. When a timeout leaves the outcome uncertain, do not resend blindly with a new actionId. See the [0.3.1 bridge protocol](<docs/bridge-protocol.md>).

The tool defaults to `render="compact"`: layout-only lines fold into `▦(width)`, consecutive repeats fold into `line ×N`, long character runs collapse into `char×N`, and diagnostic fields are dropped (measured at 55.8% saved on a real duel screen, with card names and structure preserved). Pass `render="full"` for the verbatim text; when calling `scripts/Invoke-Bridge.ps1` directly the default is still `full`, and `-Render compact` is what compresses it.

## Configuration

No configuration is usually needed: the game folder is the current working directory, the engine is found inside it, and the runtime mode is in place.

| Value | Resolution order |
| --- | --- |
| Game folder | `-GameRoot` → `ERADSH_GAME_ROOT` → `gameRoot` in `erabridge.config.json` → the current working directory |
| Engine | `-EngineExecutable` → `ERADSH_ENGINE_EXE` → the configuration value → automatic discovery in the folder |
| Runtime mode | `-RuntimeMode` → `ERADSH_RUNTIME_MODE` → the configuration value → `inplace` (in place) / `copy` (isolated copy) |

`inplace` writes your real `Sav`. An in-place build therefore snapshots this game's `Sav`: the snapshot is reused while the content is unchanged and copied again when it changes, at `~/.dsh/era-bridge/sav-snapshots/<game name>-<path hash>/sav` (that is what `savBackupPath` / `savBackupFiles` / `savBackupReused` in the build result refer to). Pass `-RefreshSavBackup` to force a new snapshot, or `-NoSavBackup` to skip it.

`erabridge.config.example.json` is a template; copy it to `erabridge.config.json` and fill it in (the file is git-ignored). Detection rules and supported engines are in [docs/engine-detection.md](docs/engine-detection.md).

> `inplace` means a bridge session writes real saves. Back up `Sav/` before experimenting, or explicitly switch to `-RuntimeMode copy`.

## Documentation

| File | Contents |
| --- | --- |
| [docs/architecture.md](docs/architecture.md) | Components, the two hosts, protocol fields, error codes, limits |
| [docs/engine-detection.md](docs/engine-detection.md) | Engine classification, selection order, runtime requirements |
| [docs/engine-compatibility.md](docs/engine-compatibility.md) | Measured matrix per engine, evolution plan |
| [docs/observation-cost.md](docs/observation-cost.md) | Measured observation cost: buffer growth, response size, filtering and delta savings |
| [TEST-REPORT.md](TEST-REPORT.md) | Measured test report and failure records |
| [PLAN.md](PLAN.md) | Design and stage acceptance |
| [tests/README.md](tests/README.md) | Test script guide |

## Known limits

- Windows only; running DSH on Linux needs a different backend.
- Numeric choices are the best-tested path; string, single-key, and timed input are less covered.
- Long single lines have no in-line character cursor yet, so a truncated line cannot be claimed as fully reassembled.
- Graphic panels, manual-takeover UI, and DSH permission and cancellation integration are not implemented.
- There is no maintained member table per Era branch; switching engines requires re-verification.

## License

[MIT](LICENSE). Games, engines, and assets are not distributed with this repository.
