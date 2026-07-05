# Log Operations

Code examples for reading and managing the Udon Network Debugger log using `uloop execute-dynamic-code`.
The log is recorded by `UdonNetworkDebugLog` (`[InitializeOnLoad]`) and captures events even when the debugger window is closed.

---

## 1. Read All Log Entries

```csharp
using System.Text;

var entries = UdonNetworkDebugger.UdonNetworkDebugLog.Entries;
if (entries.Count == 0) return "Log is empty";

var sb = new StringBuilder();
sb.AppendLine(string.Format("{0} entries:", entries.Count));
foreach (var e in entries)
{
    sb.AppendLine(string.Format("[{0:F2}s][{1}] {2}", e.Time, e.Category, e.Message));
}
return sb.ToString();
```

## 2. Read Last N Log Entries

```csharp
using System.Linq;
using System.Text;

int count = 10;
var entries = UdonNetworkDebugger.UdonNetworkDebugLog.Entries;
var recent = entries.Skip(System.Math.Max(0, entries.Count - count)).ToArray();

if (recent.Length == 0) return "Log is empty";

var sb = new StringBuilder();
sb.AppendLine(string.Format("Last {0} of {1} entries:", recent.Length, entries.Count));
foreach (var e in recent)
{
    sb.AppendLine(string.Format("[{0:F2}s][{1}] {2}", e.Time, e.Category, e.Message));
}
return sb.ToString();
```

## 3. Filter Log by Category

Categories: `NetEvent`, `Sync`, `Player`, `Owner`, `Info`

```csharp
using System.Linq;
using System.Text;

string category = "NetEvent";
var entries = UdonNetworkDebugger.UdonNetworkDebugLog.Entries
    .Where(e => e.Category == category)
    .ToArray();

if (entries.Length == 0)
    return string.Format("No entries with category '{0}'", category);

var sb = new StringBuilder();
sb.AppendLine(string.Format("{0} '{1}' entries:", entries.Length, category));
foreach (var e in entries)
{
    sb.AppendLine(string.Format("[{0:F2}s] {1}", e.Time, e.Message));
}
return sb.ToString();
```

## 4. Filter Log by Keyword

```csharp
using System.Linq;
using System.Text;

string keyword = "score";
var entries = UdonNetworkDebugger.UdonNetworkDebugLog.Entries
    .Where(e => e.Message.IndexOf(keyword, System.StringComparison.OrdinalIgnoreCase) >= 0)
    .ToArray();

if (entries.Length == 0)
    return string.Format("No entries containing '{0}'", keyword);

var sb = new StringBuilder();
sb.AppendLine(string.Format("{0} entries matching '{1}':", entries.Length, keyword));
foreach (var e in entries)
{
    sb.AppendLine(string.Format("[{0:F2}s][{1}] {2}", e.Time, e.Category, e.Message));
}
return sb.ToString();
```

## 5. Get Log Entry Count per Category

```csharp
using System.Linq;
using System.Text;

var entries = UdonNetworkDebugger.UdonNetworkDebugLog.Entries;
if (entries.Count == 0) return "Log is empty";

var groups = entries.GroupBy(e => e.Category)
    .OrderByDescending(g => g.Count());

var sb = new StringBuilder();
sb.AppendLine(string.Format("Total: {0} entries", entries.Count));
foreach (var g in groups)
{
    sb.AppendLine(string.Format("  {0}: {1}", g.Key, g.Count()));
}
return sb.ToString();
```

## 6. Clear Log

```csharp
UdonNetworkDebugger.UdonNetworkDebugLog.Clear();
return "Log cleared";
```

## 7. Enable Console Echo

When enabled, all new log entries are also printed to the Unity Console via `Debug.Log`.

```csharp
UdonNetworkDebugger.UdonNetworkDebugLog.EchoToConsole = true;
return "Console echo enabled";
```

## 8. Disable Console Echo

```csharp
UdonNetworkDebugger.UdonNetworkDebugLog.EchoToConsole = false;
return "Console echo disabled";
```

## 9. Check Console Echo Status

```csharp
return string.Format("EchoToConsole = {0}",
    UdonNetworkDebugger.UdonNetworkDebugLog.EchoToConsole);
```

## 10. Add a Custom Log Entry

Useful for marking test phases or inserting annotations.

```csharp
UdonNetworkDebugger.UdonNetworkDebugLog.Add(
    UdonNetworkDebugger.UdonNetworkDebugLog.CategoryInfo,
    "=== Test Phase 2: ownership transfer ===");
return "Marker added to log";
```

## 11. Export Log as CSV-like Format

```csharp
using System.Text;

var entries = UdonNetworkDebugger.UdonNetworkDebugLog.Entries;
if (entries.Count == 0) return "Log is empty";

var sb = new StringBuilder();
sb.AppendLine("Time,Category,Message");
foreach (var e in entries)
{
    string escaped = e.Message.Replace("\"", "\"\"");
    sb.AppendLine(string.Format("{0:F2},{1},\"{2}\"", e.Time, e.Category, escaped));
}
return sb.ToString();
```
