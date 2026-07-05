# Player & Ownership Operations

Code examples for player simulation and ownership management using `uloop execute-dynamic-code`.
All snippets require **Play Mode with ClientSim active**.

---

## 1. List All Players

```csharp
using System.Linq;

var players = VRC.SDKBase.VRCPlayerApi.AllPlayers;
if (players == null || players.Count == 0)
    return "No players";

var lines = players
    .Where(p => p != null)
    .Select(p => string.Format(
        "ID {0}: {1}{2}{3}",
        p.playerId,
        p.displayName,
        p.isLocal ? " [Local]" : "",
        p.isMaster ? " [Master]" : ""));

return string.Join("\n", lines);
```

## 2. Add a Remote Player

Spawns a remote player. Triggers `OnPlayerJoined` on all UdonBehaviours.

```csharp
VRC.SDK3.ClientSim.ClientSimMain.SpawnRemotePlayer("TestBot");
return "Remote player 'TestBot' spawned";
```

With no name (auto-generated):

```csharp
VRC.SDK3.ClientSim.ClientSimMain.SpawnRemotePlayer(null);
return "Remote player spawned (auto name)";
```

## 3. Add Multiple Remote Players

```csharp
var names = new[] { "Alice", "Bob", "Charlie" };
foreach (var name in names)
{
    VRC.SDK3.ClientSim.ClientSimMain.SpawnRemotePlayer(name);
}
return string.Format("Spawned {0} remote players", names.Length);
```

## 4. Remove a Remote Player

Removes a non-local player. Triggers `OnPlayerLeft` on all UdonBehaviours.

```csharp
using System.Linq;

var players = VRC.SDKBase.VRCPlayerApi.AllPlayers;
var remote = players?.FirstOrDefault(p => p != null && !p.isLocal);
if (remote == null) return "No remote player to remove";

string name = remote.displayName;
VRC.SDK3.ClientSim.ClientSimMain.RemovePlayer(remote);
return string.Format("Removed {0}", name);
```

## 5. Remove a Specific Player by Name

```csharp
using System.Linq;

string targetName = "TestBot";
var players = VRC.SDKBase.VRCPlayerApi.AllPlayers;
var target = players?.FirstOrDefault(p => p != null && p.displayName == targetName);
if (target == null) return string.Format("{0} not found", targetName);
if (target.isLocal) return "Cannot remove the local player";

VRC.SDK3.ClientSim.ClientSimMain.RemovePlayer(target);
return string.Format("Removed {0} (ID {1})", target.displayName, target.playerId);
```

## 6. Remove All Remote Players

```csharp
using System.Linq;

var players = VRC.SDKBase.VRCPlayerApi.AllPlayers;
var remotes = players?.Where(p => p != null && !p.isLocal).ToArray();
if (remotes == null || remotes.Length == 0) return "No remote players";

int count = remotes.Length;
foreach (var p in remotes)
{
    VRC.SDK3.ClientSim.ClientSimMain.RemovePlayer(p);
}
return string.Format("Removed {0} remote players", count);
```

## 7. Get Owner of a GameObject

```csharp
var go = UnityEngine.GameObject.Find("MyObject");
if (go == null) return "GameObject not found";

var owner = VRC.SDKBase.Networking.GetOwner(go);
if (owner == null) return "No owner";

return string.Format("Owner of {0}: {1} (ID {2})", go.name, owner.displayName, owner.playerId);
```

## 8. Transfer Ownership to a Specific Player

```csharp
using System.Linq;

string objectName = "MyObject";
string playerName = "TestBot";

var go = UnityEngine.GameObject.Find(objectName);
if (go == null) return string.Format("GameObject '{0}' not found", objectName);

var players = VRC.SDKBase.VRCPlayerApi.AllPlayers;
var target = players?.FirstOrDefault(p => p != null && p.displayName == playerName);
if (target == null) return string.Format("Player '{0}' not found", playerName);

VRC.SDKBase.Networking.SetOwner(target, go);
return string.Format("Ownership of '{0}' transferred to {1} (ID {2})",
    objectName, target.displayName, target.playerId);
```

## 9. Transfer Ownership to First Remote Player

```csharp
using System.Linq;

var go = UnityEngine.GameObject.Find("MyObject");
if (go == null) return "GameObject not found";

var players = VRC.SDKBase.VRCPlayerApi.AllPlayers;
var remote = players?.FirstOrDefault(p => p != null && !p.isLocal);
if (remote == null) return "No remote player available. Add one first.";

VRC.SDKBase.Networking.SetOwner(remote, go);
return string.Format("Owner -> {0} (ID {1})", remote.displayName, remote.playerId);
```

## 10. Transfer Ownership by Player ID

```csharp
using System.Linq;

int targetPlayerId = 2;
string objectName = "MyObject";

var go = UnityEngine.GameObject.Find(objectName);
if (go == null) return string.Format("'{0}' not found", objectName);

var players = VRC.SDKBase.VRCPlayerApi.AllPlayers;
var target = players?.FirstOrDefault(p => p != null && p.playerId == targetPlayerId);
if (target == null) return string.Format("Player ID {0} not found", targetPlayerId);

VRC.SDKBase.Networking.SetOwner(target, go);
return string.Format("Ownership of '{0}' -> {1} (ID {2})",
    objectName, target.displayName, target.playerId);
```

## 11. Check Ownership of All Synced Behaviours

```csharp
using System.Linq;
using System.Text;

var behaviours = UnityEngine.Object.FindObjectsByType<VRC.Udon.UdonBehaviour>(
    UnityEngine.FindObjectsInactive.Include, UnityEngine.FindObjectsSortMode.None)
    .Where(ub => ub.SyncMethod != VRC.SDKBase.Networking.SyncType.None)
    .ToArray();

if (behaviours.Length == 0) return "No synced behaviours found";

var sb = new StringBuilder();
foreach (var ub in behaviours)
{
    var owner = VRC.SDKBase.Networking.GetOwner(ub.gameObject);
    string ownerStr = owner != null
        ? string.Format("{0} (ID {1})", owner.displayName, owner.playerId)
        : "?";
    sb.AppendLine(string.Format("{0} [{1}] -> Owner: {2}", ub.name, ub.SyncMethod, ownerStr));
}
return sb.ToString();
```
