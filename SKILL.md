---
name: udon-network-debugger
description: "Debug VRChat Udon networking in ClientSim: inspect/edit synced variables, fire serialization events, send network events with parameters, manage remote players, read network logs. Requires Play Mode with ClientSim active."
context: fork
---

# Task

Operate the Udon Network Debugger via `npx --yes uloop-cli@2.2.0 execute-dynamic-code`: $ARGUMENTS

This skill wraps the VPM package `com.nyakomechan.udon-network-debugger` (Editor API in namespace `UdonNetworkDebugger`) and the VRChat SDK's runtime APIs to debug Udon networking without building.

## Prerequisites

- Unity Editor must be in **Play Mode** with **ClientSim active** for most operations.
- If not in Play Mode, start it first: `npx --yes uloop-cli@2.2.0 control-play-mode --action Play`
- Wait ~2 seconds after entering Play Mode before running debugger commands.

## Workflow

1. Read the relevant reference file(s) from the sections below
2. Identify the target UdonBehaviour by GameObject name (use `find-game-objects` or the list-all snippet if unsure)
3. Construct C# code based on the reference examples
4. For multiline snippets, write to a `.csx` file and use `--code-file <path>`; for one-liners use `--code '<code>'`
5. After mutations (variable writes, event sends), verify the result by reading back or checking logs
6. Report the result

## PowerShell Quoting

Code goes in single quotes. Inner double quotes become `""`:

```powershell
npx --yes uloop-cli@2.2.0 execute-dynamic-code --code 'var ub = UnityEngine.GameObject.Find(""MyObject"").GetComponent<VRC.Udon.UdonBehaviour>(); return ub.GetProgramVariable(""score"");'
```

For multiline, write a `.csx` file to the scratchpad directory and use `--code-file`.

## Operation Categories

| # | Operation | Description |
|---|-----------|-------------|
| 1 | **List UdonBehaviours** | Find all UdonBehaviours in the scene with program/sync info |
| 2 | **Read synced variable** | Get current value of a `[UdonSynced]` variable |
| 3 | **Write synced variable** | Set a synced variable via `SetProgramVariable` |
| 4 | **Simulate deserialization** | Write + fire `OnDeserialization` (simulates receiving sync from remote) |
| 5 | **Sync round-trip** | `OnPreSerialization` -> `OnPostSerialization` -> `OnDeserialization` |
| 6 | **Send network event** | `SendCustomNetworkEvent` with optional parameters |
| 7 | **Send local event** | `SendCustomEvent` (no networking) |
| 8 | **List entry points** | Get all public event entry points on a behaviour |
| 9 | **Request serialization** | Call `RequestSerialization()` |
| 10 | **Add remote player** | Spawn a remote player via ClientSim |
| 11 | **Remove remote player** | Remove a remote player via ClientSim |
| 12 | **List players** | Show all VRCPlayerApi players |
| 13 | **Transfer ownership** | Change owner of a GameObject |
| 14 | **Read network log** | Get entries from UdonNetworkDebugLog |
| 15 | **Clear network log** | Clear all log entries |
| 16 | **Read all synced variables** | Dump all synced variable names, types, and values |
| 17 | **Echo log to Console** | Toggle `EchoToConsole` on the logger |

## Code Examples

For detailed code examples for each operation, see:

- **Core operations**: See [references/debugger-operations.md](references/debugger-operations.md)
  - List behaviours, read/write synced variables, simulate deserialization, sync round-trip, send events, list entry points
- **Player & ownership**: See [references/player-operations.md](references/player-operations.md)
  - Add/remove remote players, list players, transfer ownership
- **Log operations**: See [references/log-operations.md](references/log-operations.md)
  - Read/clear/filter network log, toggle console echo

## Key APIs

| API | Source | Purpose |
|-----|--------|---------|
| `UdonBehaviour.GetProgramVariable(name)` | VRC.Udon | Read any Udon variable |
| `UdonBehaviour.SetProgramVariable(name, value)` | VRC.Udon | Write any Udon variable |
| `UdonBehaviour.GetProgramVariableType(name)` | VRC.Udon | Get variable's C# type |
| `UdonBehaviour.GetPrograms()` | VRC.Udon | List all entry point names |
| `UdonBehaviour.SendCustomNetworkEvent(target, name, ...)` | VRC.Udon | Send network event (0-8 params) |
| `UdonBehaviour.SendCustomEvent(name)` | VRC.Udon | Send local event |
| `UdonBehaviour.RequestSerialization()` | VRC.Udon | Request sync |
| `UdonBehaviour.OnPreSerialization()` | VRC.Udon | Fire pre-serialization callback |
| `UdonBehaviour.OnPostSerialization(result)` | VRC.Udon | Fire post-serialization callback |
| `UdonBehaviour.OnDeserialization(result)` | VRC.Udon | Fire deserialization callback |
| `UdonBehaviour.SyncMetadataTable` | VRC.Udon | Access synced variable metadata |
| `Networking.GetOwner(gameObject)` | VRC.SDKBase | Get current owner |
| `Networking.SetOwner(player, gameObject)` | VRC.SDKBase | Transfer ownership |
| `ClientSimMain.SpawnRemotePlayer(name)` | VRC.SDK3.ClientSim | Add a remote player |
| `ClientSimMain.RemovePlayer(player)` | VRC.SDK3.ClientSim | Remove a player |
| `VRCPlayerApi.AllPlayers` | VRC.SDKBase | Get all players |
| `UdonNetworkDebugLog.Entries` | UdonNetworkDebugger | Read log entries |
| `UdonNetworkDebugLog.Clear()` | UdonNetworkDebugger | Clear log |
| `UdonNetworkDebugLog.EchoToConsole` | UdonNetworkDebugger | Toggle console echo |

## Important Notes

- **ClientSim limitation**: `NetworkEventTarget.Others` events are logged but not executed (single-client simulation).
- **RequestSerialization alone does NOT fire OnPreSerialization** in ClientSim. Use the sync round-trip pattern instead.
- **Array-type synced variables** can be read but not edited via the UI or simple code snippets.
- **Parameter count limit**: `SendCustomNetworkEvent` supports up to 8 parameters.
- The debugger's log hook uses reflection on `NetworkCalling.SendCustomNetworkEventProxy` (internal SDK API). If the SDK updates break this, only logging is affected.
