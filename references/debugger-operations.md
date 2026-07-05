# Debugger Core Operations

Code examples for Udon Network Debugger core operations using `uloop execute-dynamic-code`.
All snippets require **Play Mode with ClientSim active**.

## Important Notes

- Replace `"MyObject"` with the actual GameObject name.
- Replace `"score"`, `"health"`, etc. with actual variable names.
- Use `string.Format()` over `$"..."` for PowerShell compatibility.
- For multiline snippets, write to a `.csx` file and use `--code-file`.

---

## 1. List All UdonBehaviours in Scene

```csharp
using System.Linq;

var behaviours = UnityEngine.Object.FindObjectsByType<VRC.Udon.UdonBehaviour>(
    UnityEngine.FindObjectsInactive.Include, UnityEngine.FindObjectsSortMode.None);

var lines = behaviours.Select(ub => string.Format(
    "{0} | {1} | Sync:{2}",
    ub.name,
    ub.programSource != null ? ub.programSource.name : "(no program)",
    ub.SyncMethod));

return string.Join("\n", lines);
```

## 2. Read a Synced Variable

```csharp
var ub = UnityEngine.GameObject.Find("MyObject")
    .GetComponent<VRC.Udon.UdonBehaviour>();
return ub.GetProgramVariable("score");
```

## 3. Read All Synced Variables on a Behaviour

```csharp
using System.Linq;
using System.Text;

var ub = UnityEngine.GameObject.Find("MyObject")
    .GetComponent<VRC.Udon.UdonBehaviour>();

var table = ub.SyncMetadataTable;
var allMeta = table?.GetAllSyncMetadata()?.ToArray();
if (allMeta == null || allMeta.Length == 0)
    return "No synced variables";

var sb = new StringBuilder();
foreach (var meta in allMeta)
{
    string name = meta.Name;
    var type = ub.GetProgramVariableType(name);
    object value = ub.GetProgramVariable(name);
    sb.AppendLine(string.Format("{0} ({1}) = {2}", name, type?.Name ?? "?", value));
}
return sb.ToString();
```

## 4. Write a Synced Variable (Owner-side Change)

Sets the value without firing any callbacks. Equivalent to the owner changing the value locally.

```csharp
var ub = UnityEngine.GameObject.Find("MyObject")
    .GetComponent<VRC.Udon.UdonBehaviour>();
ub.SetProgramVariable("score", (int)42);
return string.Format("score = {0}", ub.GetProgramVariable("score"));
```

> **Type casting is required.** `(int)42`, `(float)1.5f`, `(bool)true`, `"hello"` etc.
> For VRCUrl: `new VRC.SDKBase.VRCUrl("https://example.com")`

## 5. Simulate Deserialization (Remote Sync Receive)

Sets the value and fires `OnDeserialization`, simulating what happens when a remote client receives a synced variable update.

```csharp
var ub = UnityEngine.GameObject.Find("MyObject")
    .GetComponent<VRC.Udon.UdonBehaviour>();
ub.SetProgramVariable("score", (int)99);
ub.OnDeserialization(new VRC.Udon.Common.DeserializationResult(
    UnityEngine.Time.timeSinceLevelLoad,
    UnityEngine.Time.timeSinceLevelLoad,
    false));
return string.Format("Deserialization simulated. score = {0}", ub.GetProgramVariable("score"));
```

## 6. Sync Round-Trip

Fires the full serialization cycle: `OnPreSerialization` -> `OnPostSerialization` -> `OnDeserialization`.
Tests the complete send-then-receive flow in a single client.

```csharp
using System.Linq;

var ub = UnityEngine.GameObject.Find("MyObject")
    .GetComponent<VRC.Udon.UdonBehaviour>();

ub.OnPreSerialization();

int varCount = ub.SyncMetadataTable?.GetAllSyncMetadata()?.Count() ?? 0;
ub.OnPostSerialization(new VRC.Udon.Common.SerializationResult(true, varCount * 4));

ub.OnDeserialization(new VRC.Udon.Common.DeserializationResult(
    UnityEngine.Time.timeSinceLevelLoad,
    UnityEngine.Time.timeSinceLevelLoad,
    false));

return "Sync round-trip complete";
```

## 7. Request Serialization

Calls `RequestSerialization()`. In ClientSim this only triggers the hook notification (logged by the debugger) but does **not** fire `OnPreSerialization`.

```csharp
var ub = UnityEngine.GameObject.Find("MyObject")
    .GetComponent<VRC.Udon.UdonBehaviour>();
ub.RequestSerialization();
return "RequestSerialization called";
```

## 8. Send Network Event (No Parameters)

```csharp
var ub = UnityEngine.GameObject.Find("MyObject")
    .GetComponent<VRC.Udon.UdonBehaviour>();
ub.SendCustomNetworkEvent(
    VRC.Udon.Common.Interfaces.NetworkEventTarget.All,
    "Ping");
return "Sent Ping to All";
```

## 9. Send Network Event with Parameters

```csharp
var ub = UnityEngine.GameObject.Find("MyObject")
    .GetComponent<VRC.Udon.UdonBehaviour>();
ub.SendCustomNetworkEvent(
    VRC.Udon.Common.Interfaces.NetworkEventTarget.All,
    "Damage",
    (int)50,
    "headshot");
return "Sent Damage(50, headshot) to All";
```

> Parameters are positional. Match the order and types of the `[NetworkCallable]` method signature.
> Maximum 8 parameters. Each parameter must be explicitly typed: `(int)50`, `(float)1.5f`, `(bool)true`, `"text"`.

## 10. Send Local Event (No Network)

```csharp
var ub = UnityEngine.GameObject.Find("MyObject")
    .GetComponent<VRC.Udon.UdonBehaviour>();
ub.SendCustomEvent("DoSomething");
return "Sent local event DoSomething";
```

## 11. List All Entry Points on a Behaviour

```csharp
using System.Linq;

var ub = UnityEngine.GameObject.Find("MyObject")
    .GetComponent<VRC.Udon.UdonBehaviour>();

string[] programs = ub.GetPrograms()
    .Where(name => !name.StartsWith("_"))
    .OrderBy(name => name)
    .ToArray();

return string.Format("{0} public entry points:\n{1}",
    programs.Length,
    string.Join("\n", programs));
```

## 12. Fire OnDeserialization Only

Fires `OnDeserialization` without changing any variables. Useful after manually writing variables to test the receive handler.

```csharp
var ub = UnityEngine.GameObject.Find("MyObject")
    .GetComponent<VRC.Udon.UdonBehaviour>();
ub.OnDeserialization(new VRC.Udon.Common.DeserializationResult(
    UnityEngine.Time.timeSinceLevelLoad,
    UnityEngine.Time.timeSinceLevelLoad,
    false));
return "OnDeserialization fired";
```

## 13. Write Multiple Variables Then Simulate Receive

```csharp
var ub = UnityEngine.GameObject.Find("MyObject")
    .GetComponent<VRC.Udon.UdonBehaviour>();

ub.SetProgramVariable("health", (int)50);
ub.SetProgramVariable("isAlive", (bool)true);
ub.SetProgramVariable("playerName", "TestPlayer");

ub.OnDeserialization(new VRC.Udon.Common.DeserializationResult(
    UnityEngine.Time.timeSinceLevelLoad,
    UnityEngine.Time.timeSinceLevelLoad,
    false));

return string.Format("health={0}, isAlive={1}, playerName={2}",
    ub.GetProgramVariable("health"),
    ub.GetProgramVariable("isAlive"),
    ub.GetProgramVariable("playerName"));
```

## 14. Find UdonBehaviour by Program Name

When multiple UdonBehaviours exist, find one by its UdonSharp script name.

```csharp
using System.Linq;

string targetProgram = "ScoreManager";

var ub = UnityEngine.Object.FindObjectsByType<VRC.Udon.UdonBehaviour>(
    UnityEngine.FindObjectsInactive.Include, UnityEngine.FindObjectsSortMode.None)
    .FirstOrDefault(b => b.programSource != null && b.programSource.name == targetProgram);

if (ub == null) return string.Format("{0} not found", targetProgram);
return string.Format("Found {0} on GameObject '{1}' (Sync:{2})",
    targetProgram, ub.name, ub.SyncMethod);
```
