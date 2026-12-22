[Українська](CSharp-Practical-Guide) · [Русский](RU-CSharp-Practical-Guide) · [English](EN-CSharp-Practical-Guide) · [Deutsch](DE-CSharp-Practical-Guide) · [Français](FR-CSharp-Practical-Guide) · [Italiano](IT-CSharp-Practical-Guide) · [Español](ES-CSharp-Practical-Guide) · [繁體中文](ZH-TW-CSharp-Practical-Guide) · [日本語](JA-CSharp-Practical-Guide) · [한국어](KO-CSharp-Practical-Guide)

# 實務上選擇 C# 結構

[實務指南](ZH-TW-CSharp-Language-Manual) · [C# 14 功能](ZH-TW-CSharp-14-Examples) · [遊戲 API](ZH-TW-Runtime-API-Alphabetical-Index)

請按照資料形式與作業持續時間選擇語法。每個範例都可以在 .NET 10 以獨立的 `.cs` 檔執行。若要在 `.csx` 執行遊戲操作，請使用目前工作階段的 API。

- [讀取數字](ZH-TW-CSharp-Practical-Guide#validated-input)
- [依狀態選擇動作](ZH-TW-CSharp-Practical-Guide#state-pattern)
- [集合和字典](ZH-TW-CSharp-Practical-Guide#state-collections)
- [擷取 LINQ 快照](ZH-TW-CSharp-Practical-Guide#query-snapshot)
- [可取消的等待](ZH-TW-CSharp-Practical-Guide#async-cancellation)
- [管理串流的擁有權](ZH-TW-CSharp-Practical-Guide#resource-ownership)
- [記錄和 JSON](ZH-TW-CSharp-Practical-Guide#structured-data)

<a id="validated-input"></a>

## 讀取數字

使用 `TryParse` 處理設定值與使用者輸入。對機器讀取的資料指定文化特性。`checked` 可偵測可能掩蓋錯誤計算的溢位。 [讀取數字](ZH-TW-CSharp-Conversions)

### 精簡範例

```csharp
// PROJECT-EXAMPLE
if (int.TryParse("12", out int count))
    System.Console.WriteLine(count);
```

輸出

```text
12
```

### 完整範例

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

輸出

```text
35
```

<a id="state-pattern"></a>

## 依狀態選擇動作

若每種狀態都只對應一個結果，可使用 switch 運算式。各分支依序比對。如果分支會執行多個動作或變更遊戲狀態，可使用具明確檢查的 `if` 或 switch 陳述式。 [依狀態選擇動作](ZH-TW-CSharp-Patterns)

### 精簡範例

```csharp
// PROJECT-EXAMPLE
int retries = 4;
string action = retries switch { >= 3 => "skip", _ => "try" };
System.Console.WriteLine(action);
```

輸出

```text
skip
```

### 完整範例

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

輸出

```text
retry
```

<a id="state-collections"></a>

## 集合和字典

使用 `HashSet<T>` 檢查成員資格及保存唯一的識別碼。`Dictionary<TKey, TValue>` 可為每個索引鍵關聯值。`List<T>` 適用於有順序且可包含重複項目的序列。 [集合和字典](ZH-TW-CSharp-Collections)

### 精簡範例

```csharp
// PROJECT-EXAMPLE
using System.Collections.Generic;

var ids = new HashSet<int> { 2, 2, 3 };
System.Console.WriteLine(ids.Count);
```

輸出

```text
2
```

### 完整範例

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

輸出

```text
2, 16
```

<a id="query-snapshot"></a>

## 擷取 LINQ 快照

每次逐一列舉時，`Where` 查詢都會讀取來源。若後續程式碼須使用同一份快照，請呼叫 `ToArray()`。若只需列舉一次，通常無須另外配置陣列。 [擷取 LINQ 快照](ZH-TW-CSharp-LINQ)

### 精簡範例

```csharp
// PROJECT-EXAMPLE
using System.Linq;

int[] snapshot = new[] { 2, 8 }.Where(n => n > 2).ToArray();
System.Console.WriteLine(snapshot[0]);
```

輸出

```text
8
```

### 完整範例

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

輸出

```text
2, 3
```

<a id="async-cancellation"></a>

## 可取消的等待

將權杖傳給支援取消的非同步作業。在可以安全結束的位置處理取消。遊戲指令碼可使用引擎的 `WaitAsync` 等待並支援取消。 [可取消的等待](ZH-TW-CSharp-Cancellation)

### 精簡範例

```csharp
// PROJECT-EXAMPLE
await System.Threading.Tasks.Task.Delay(1);
System.Console.WriteLine("done");
```

輸出

```text
done
```

### 完整範例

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

輸出

```text
cancelled
```

<a id="resource-ownership"></a>

## 管理串流的擁有權

`using var` 宣告會在範圍結束時處置資源。如果包裝物件只是借用串流，請用 `leaveOpen: true` 在寫入結束後繼續保留串流。 [管理串流的擁有權](ZH-TW-CSharp-Resources)

### 精簡範例

```csharp
// PROJECT-EXAMPLE
using var stream = new System.IO.MemoryStream();
stream.WriteByte(42);
System.Console.WriteLine(stream.Length);
```

輸出

```text
1
```

### 完整範例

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

輸出

```text
3
```

<a id="structured-data"></a>

## 記錄和 JSON

記錄適用於路徑參數之類的小型資料模型。還原序列化之後，檢查 `null` 和應用程式規則。結構正確的 JSON 仍可能包含不允許的值。 [記錄和 JSON](ZH-TW-CSharp-Files-JSON)

### 精簡範例

```csharp
// PROJECT-EXAMPLE
using System.Text.Json;

System.Console.WriteLine(JsonSerializer.Serialize(new { Count = 2 }));
```

輸出

```text
{"Count":2}
```

### 完整範例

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

輸出

```text
east, 6
```
