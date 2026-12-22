[Українська](CSharp-Practical-Guide) · [Русский](RU-CSharp-Practical-Guide) · [English](EN-CSharp-Practical-Guide) · [Deutsch](DE-CSharp-Practical-Guide) · [Français](FR-CSharp-Practical-Guide) · [Italiano](IT-CSharp-Practical-Guide) · [Español](ES-CSharp-Practical-Guide) · [繁體中文](ZH-TW-CSharp-Practical-Guide) · [日本語](JA-CSharp-Practical-Guide) · [한국어](KO-CSharp-Practical-Guide)

# Choosing C# constructs in practice

[Practical guide](EN-CSharp-Language-Manual) · [C# 14 features](EN-CSharp-14-Examples) · [Game API](EN-Runtime-API-Alphabetical-Index)

Choose a construct according to the shape of the data and how long the operation lasts. Run each example separately as a .NET 10 .cs file. Use the active session API when working with game actions in a .csx script.

- [Read a number](EN-CSharp-Practical-Guide#validated-input)
- [Pick an action from state](EN-CSharp-Practical-Guide#state-pattern)
- [Sets and dictionaries](EN-CSharp-Practical-Guide#state-collections)
- [Take a LINQ snapshot](EN-CSharp-Practical-Guide#query-snapshot)
- [Wait with cancellation](EN-CSharp-Practical-Guide#async-cancellation)
- [Manage stream ownership](EN-CSharp-Practical-Guide#resource-ownership)
- [Records and JSON](EN-CSharp-Practical-Guide#structured-data)

<a id="validated-input"></a>

## Read a number

Use `TryParse` for configuration values and user input. Specify a culture for machine-readable data. `checked` catches overflow when wrapping could hide an invalid calculation. [Read a number](EN-CSharp-Conversions)

### Short example

```csharp
// PROJECT-EXAMPLE
if (int.TryParse("12", out int count))
    System.Console.WriteLine(count);
```

Output

```text
12
```

### Worked example

```csharp
// PROJECT-EXAMPLE
using System;
using System.Globalization;

string input = "42";
if (!int.TryParse(input, NumberStyles.None, CultureInfo.InvariantCulture, out int amount))
    throw new ArgumentException("Expected a non-negative whole number.");

int remaining = checked(amount - 7);
Console.WriteLine(remaining);
```

Output

```text
35
```

<a id="state-pattern"></a>

## Pick an action from state

Use a switch expression when a decision maps one state to one result. Arms run in order. When a branch performs several actions or changes game state, an `if` or statement `switch` leaves room for explicit checks. [Pick an action from state](EN-CSharp-Patterns)

### Short example

```csharp
// PROJECT-EXAMPLE
int retries = 4;
string action = retries switch { >= 3 => "skip", _ => "try" };
System.Console.WriteLine(action);
```

Output

```text
skip
```

### Worked example

```csharp
// PROJECT-EXAMPLE
using System;

var step = new Step(Completed: false, Attempts: 2);
string decision = step switch
{
    { Completed: true } => "done",
    { Attempts: >= 3 } => "skip",
    _ => "retry"
};
Console.WriteLine(decision);

sealed record Step(bool Completed, int Attempts);
```

Output

```text
retry
```

<a id="state-collections"></a>

## Sets and dictionaries

Use a `HashSet<T>` for membership and unique identifiers. A `Dictionary<TKey, TValue>` associates a value with each key. A `List<T>` suits an ordered sequence that allows duplicates. [Sets and dictionaries](EN-CSharp-Collections)

### Short example

```csharp
// PROJECT-EXAMPLE
using System.Collections.Generic;

var ids = new HashSet<int> { 2, 2, 3 };
System.Console.WriteLine(ids.Count);
```

Output

```text
2
```

### Worked example

```csharp
// PROJECT-EXAMPLE
using System;
using System.Collections.Generic;

var visited = new HashSet<int>();
var amounts = new Dictionary<int, int>();
foreach (int id in new[] { 4, 8, 4 })
{
    if (visited.Add(id))
        amounts[id] = id * 2;
}
Console.WriteLine($"{amounts.Count}, {amounts[8]}");
```

Output

```text
2, 16
```

<a id="query-snapshot"></a>

## Take a LINQ snapshot

A `Where` query reads its source whenever it is enumerated. Use `ToArray()` when later code needs to observe one snapshot. For one pass over a sequence, a separate array is usually unnecessary. [Take a LINQ snapshot](EN-CSharp-LINQ)

### Short example

```csharp
// PROJECT-EXAMPLE
using System.Linq;

int[] snapshot = new[] { 2, 8 }.Where(n => n > 2).ToArray();
System.Console.WriteLine(snapshot[0]);
```

Output

```text
8
```

### Worked example

```csharp
// PROJECT-EXAMPLE
using System;
using System.Collections.Generic;
using System.Linq;

var values = new List<int> { 4, 7, 9 };
var query = values.Where(value => value >= 7);
int[] snapshot = query.ToArray();
values.Add(11);
Console.WriteLine($"{snapshot.Length}, {query.Count()}");
```

Output

```text
2, 3
```

<a id="async-cancellation"></a>

## Wait with cancellation

Pass the token into async work that supports cancellation. Catch cancellation at a boundary where you can finish cleanly. In game scripts, use the engine’s `WaitAsync` for a cancellable delay. [Wait with cancellation](EN-CSharp-Cancellation)

### Short example

```csharp
// PROJECT-EXAMPLE
await System.Threading.Tasks.Task.Delay(1);
System.Console.WriteLine("done");
```

Output

```text
done
```

### Worked example

```csharp
// PROJECT-EXAMPLE
using System;
using System.Threading;
using System.Threading.Tasks;

using var cancel = new CancellationTokenSource();
cancel.Cancel();
try
{
    await Task.Delay(200, cancel.Token);
}
catch (OperationCanceledException) when (cancel.IsCancellationRequested)
{
    Console.WriteLine("cancelled");
}
```

Output

```text
cancelled
```

<a id="resource-ownership"></a>

## Manage stream ownership

A `using var` declaration disposes its resource when the scope ends. If a wrapper borrows a stream, use `leaveOpen: true` to keep the original stream usable after the wrapper is disposed. [Manage stream ownership](EN-CSharp-Resources)

### Short example

```csharp
// PROJECT-EXAMPLE
using var stream = new System.IO.MemoryStream();
stream.WriteByte(42);
System.Console.WriteLine(stream.Length);
```

Output

```text
1
```

### Worked example

```csharp
// PROJECT-EXAMPLE
using System;
using System.IO;

using var stream = new MemoryStream();
using (var writer = new StreamWriter(stream, leaveOpen: true))
{
    writer.Write("oak");
}
Console.WriteLine(stream.Length);
```

Output

```text
3
```

<a id="structured-data"></a>

## Records and JSON

Use a record for small data models, such as route parameters. After deserialization, check for `null` and validate your own rules. A valid JSON structure does not establish valid domain values. [Records and JSON](EN-CSharp-Files-JSON)

### Short example

```csharp
// PROJECT-EXAMPLE
using System.Text.Json;

System.Console.WriteLine(JsonSerializer.Serialize(new { Count = 2 }));
```

Output

```text
{"Count":2}
```

### Worked example

```csharp
// PROJECT-EXAMPLE
using System;
using System.Text.Json;

var original = new StepData("east", 6);
string json = JsonSerializer.Serialize(original);
var restored = JsonSerializer.Deserialize<StepData>(json)
    ?? throw new InvalidOperationException("Missing step data.");
Console.WriteLine($"{restored.Direction}, {restored.Cells}");

sealed record StepData(string Direction, int Cells);
```

Output

```text
east, 6
```
