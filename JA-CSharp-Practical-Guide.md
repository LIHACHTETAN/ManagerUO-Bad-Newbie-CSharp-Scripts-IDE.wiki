[Українська](CSharp-Practical-Guide) · [Русский](RU-CSharp-Practical-Guide) · [English](EN-CSharp-Practical-Guide) · [Deutsch](DE-CSharp-Practical-Guide) · [Français](FR-CSharp-Practical-Guide) · [Italiano](IT-CSharp-Practical-Guide) · [Español](ES-CSharp-Practical-Guide) · [繁體中文](ZH-TW-CSharp-Practical-Guide) · [日本語](JA-CSharp-Practical-Guide) · [한국어](KO-CSharp-Practical-Guide)

# 実践で選ぶ C# の構文

[実践ガイド](JA-CSharp-Language-Manual) · [C# 14 の機能](JA-CSharp-14-Examples) · [ゲーム API](JA-Runtime-API-Alphabetical-Index)

データの形と処理の寿命に合わせて構文を選びます。各例は .NET 10 の個別の `.cs` ファイルとして実行できます。ゲーム操作を `.csx` に書くときは、アクティブなセッションの API を使います。

- [数値を読み取る](JA-CSharp-Practical-Guide#validated-input)
- [状態に応じて動作を選ぶ](JA-CSharp-Practical-Guide#state-pattern)
- [セットと辞書](JA-CSharp-Practical-Guide#state-collections)
- [LINQ のスナップショットを取る](JA-CSharp-Practical-Guide#query-snapshot)
- [キャンセルできる待機](JA-CSharp-Practical-Guide#async-cancellation)
- [ストリームの所有権を管理する](JA-CSharp-Practical-Guide#resource-ownership)
- [レコードと JSON](JA-CSharp-Practical-Guide#structured-data)

<a id="validated-input"></a>

## 数値を読み取る

設定やユーザー入力には `TryParse` を使います。機械処理向けのデータではカルチャを指定します。`checked` によって、誤りを隠しかねないオーバーフローを検出できます。 [数値を読み取る](JA-CSharp-Conversions)

### 短い例

```csharp
// PROJECT-EXAMPLE
if (int.TryParse("12", out int count))
    System.Console.WriteLine(count);
```

出力

```text
12
```

### 実践例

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

出力

```text
35
```

<a id="state-pattern"></a>

## 状態に応じて動作を選ぶ

状態から一つの結果を選ぶときは、switch 式が便利です。アームは記述順に判定されます。複数の操作やゲーム状態の更新を行う分岐では、`if` や switch ステートメントでチェックを明示します。 [状態に応じて動作を選ぶ](JA-CSharp-Patterns)

### 短い例

```csharp
// PROJECT-EXAMPLE
int retries = 4;
string action = retries switch { >= 3 => "skip", _ => "try" };
System.Console.WriteLine(action);
```

出力

```text
skip
```

### 実践例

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

出力

```text
retry
```

<a id="state-collections"></a>

## セットと辞書

所属判定や一意な ID には `HashSet<T>` を使います。`Dictionary<TKey, TValue>` はキーと値を対応付けます。順序があり重複も許す列なら `List<T>` が適しています。 [セットと辞書](JA-CSharp-Collections)

### 短い例

```csharp
// PROJECT-EXAMPLE
using System.Collections.Generic;

var ids = new HashSet<int> { 2, 2, 3 };
System.Console.WriteLine(ids.Count);
```

出力

```text
2
```

### 実践例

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

出力

```text
2, 16
```

<a id="query-snapshot"></a>

## LINQ のスナップショットを取る

`Where` は列挙するたびにデータ元を読みます。後の処理で同じ時点の結果が必要なら `ToArray()` を使います。一度しか列挙しない場合は中間配列が不要なこともあります。 [LINQ のスナップショットを取る](JA-CSharp-LINQ)

### 短い例

```csharp
// PROJECT-EXAMPLE
using System.Linq;

int[] snapshot = new[] { 2, 8 }.Where(n => n > 2).ToArray();
System.Console.WriteLine(snapshot[0]);
```

出力

```text
8
```

### 実践例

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

出力

```text
2, 3
```

<a id="async-cancellation"></a>

## キャンセルできる待機

キャンセルに対応する非同期処理にトークンを渡します。安全に終了できる箇所でキャンセルを扱います。ゲームスクリプトの待機には、エンジンの `WaitAsync` を使えます。 [キャンセルできる待機](JA-CSharp-Cancellation)

### 短い例

```csharp
// PROJECT-EXAMPLE
await System.Threading.Tasks.Task.Delay(1);
System.Console.WriteLine("done");
```

出力

```text
done
```

### 実践例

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

出力

```text
cancelled
```

<a id="resource-ownership"></a>

## ストリームの所有権を管理する

`using var` のスコープを抜けるとリソースが破棄されます。ラッパーがストリームを借りている場合は、`leaveOpen: true` によって書き込み完了後も元のストリームを使えます。 [ストリームの所有権を管理する](JA-CSharp-Resources)

### 短い例

```csharp
// PROJECT-EXAMPLE
using var stream = new System.IO.MemoryStream();
stream.WriteByte(42);
System.Console.WriteLine(stream.Length);
```

出力

```text
1
```

### 実践例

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

出力

```text
3
```

<a id="structured-data"></a>

## レコードと JSON

経路の設定など、小規模なデータモデルにはレコードが便利です。逆シリアル化の後で `null` とアプリ固有の制約を確認します。構造が正しい JSON にも、許可されない値が含まれることがあります。 [レコードと JSON](JA-CSharp-Files-JSON)

### 短い例

```csharp
// PROJECT-EXAMPLE
using System.Text.Json;

System.Console.WriteLine(JsonSerializer.Serialize(new { Count = 2 }));
```

出力

```text
{"Count":2}
```

### 実践例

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

出力

```text
east, 6
```
