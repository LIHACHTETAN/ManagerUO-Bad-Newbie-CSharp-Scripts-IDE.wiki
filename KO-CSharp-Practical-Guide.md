[Українська](CSharp-Practical-Guide) · [Русский](RU-CSharp-Practical-Guide) · [English](EN-CSharp-Practical-Guide) · [Deutsch](DE-CSharp-Practical-Guide) · [Français](FR-CSharp-Practical-Guide) · [Italiano](IT-CSharp-Practical-Guide) · [Español](ES-CSharp-Practical-Guide) · [繁體中文](ZH-TW-CSharp-Practical-Guide) · [日本語](JA-CSharp-Practical-Guide) · [한국어](KO-CSharp-Practical-Guide)

# 실무에서 C# 구문 선택하기

[실무 가이드](KO-CSharp-Language-Manual) · [C# 14 기능](KO-CSharp-14-Examples) · [게임 API](KO-Runtime-API-Alphabetical-Index)

데이터의 형태와 작업이 지속되는 시간에 따라 구문을 선택하세요. 각 예제는 .NET 10의 독립된 `.cs` 파일로 실행할 수 있습니다. 게임 동작을 `.csx`에 작성할 때는 활성 세션의 API를 사용하세요.

- [숫자 읽기](KO-CSharp-Practical-Guide#validated-input)
- [상태에 따라 동작 선택](KO-CSharp-Practical-Guide#state-pattern)
- [집합과 사전](KO-CSharp-Practical-Guide#state-collections)
- [LINQ 스냅샷 만들기](KO-CSharp-Practical-Guide#query-snapshot)
- [취소를 지원하는 대기](KO-CSharp-Practical-Guide#async-cancellation)
- [스트림 소유권 관리](KO-CSharp-Practical-Guide#resource-ownership)
- [레코드와 JSON](KO-CSharp-Practical-Guide#structured-data)

<a id="validated-input"></a>

## 숫자 읽기

설정과 사용자 입력에는 `TryParse`를 사용하세요. 기계가 읽는 데이터에는 문화권을 명시합니다. `checked`는 잘못된 계산을 감출 수 있는 오버플로를 찾아냅니다. [숫자 읽기](KO-CSharp-Conversions)

### 짧은 예제

```csharp
// PROJECT-EXAMPLE
if (int.TryParse("12", out int count))
    System.Console.WriteLine(count);
```

출력

```text
12
```

### 실전 예제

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

출력

```text
35
```

<a id="state-pattern"></a>

## 상태에 따라 동작 선택

상태를 결과 하나로 바꿀 때는 switch 식을 사용합니다. 분기는 작성한 순서대로 검사됩니다. 여러 동작을 수행하거나 게임 상태를 바꾸면 `if` 또는 switch 문으로 검사를 명시합니다. [상태에 따라 동작 선택](KO-CSharp-Patterns)

### 짧은 예제

```csharp
// PROJECT-EXAMPLE
int retries = 4;
string action = retries switch { >= 3 => "skip", _ => "try" };
System.Console.WriteLine(action);
```

출력

```text
skip
```

### 실전 예제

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

출력

```text
retry
```

<a id="state-collections"></a>

## 집합과 사전

소속을 확인하고 중복 없는 ID를 보관하려면 `HashSet<T>`를 사용하세요. `Dictionary<TKey, TValue>`는 키에 값을 연결합니다. 순서가 있고 중복이 허용되는 시퀀스에는 `List<T>`가 맞습니다. [집합과 사전](KO-CSharp-Collections)

### 짧은 예제

```csharp
// PROJECT-EXAMPLE
using System.Collections.Generic;

var ids = new HashSet<int> { 2, 2, 3 };
System.Console.WriteLine(ids.Count);
```

출력

```text
2
```

### 실전 예제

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

출력

```text
2, 16
```

<a id="query-snapshot"></a>

## LINQ 스냅샷 만들기

`Where` 쿼리는 열거할 때마다 원본을 읽습니다. 이후 코드에서 같은 시점의 결과가 필요하면 `ToArray()`를 사용합니다. 한 번만 순회하면 중간 배열이 대개 필요 없습니다. [LINQ 스냅샷 만들기](KO-CSharp-LINQ)

### 짧은 예제

```csharp
// PROJECT-EXAMPLE
using System.Linq;

int[] snapshot = new[] { 2, 8 }.Where(n => n > 2).ToArray();
System.Console.WriteLine(snapshot[0]);
```

출력

```text
8
```

### 실전 예제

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

출력

```text
2, 3
```

<a id="async-cancellation"></a>

## 취소를 지원하는 대기

취소를 지원하는 비동기 작업에 토큰을 전달하세요. 정상적으로 정리할 수 있는 위치에서 취소를 처리합니다. 게임 스크립트의 대기에는 엔진의 `WaitAsync`를 사용하세요. [취소를 지원하는 대기](KO-CSharp-Cancellation)

### 짧은 예제

```csharp
// PROJECT-EXAMPLE
await System.Threading.Tasks.Task.Delay(1);
System.Console.WriteLine("done");
```

출력

```text
done
```

### 실전 예제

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

출력

```text
cancelled
```

<a id="resource-ownership"></a>

## 스트림 소유권 관리

`using var` 선언은 범위가 끝날 때 리소스를 해제합니다. 래퍼가 스트림을 빌려 쓴다면 `leaveOpen: true`를 지정해 쓰기가 끝난 후에도 원래 스트림을 사용할 수 있습니다. [스트림 소유권 관리](KO-CSharp-Resources)

### 짧은 예제

```csharp
// PROJECT-EXAMPLE
using var stream = new System.IO.MemoryStream();
stream.WriteByte(42);
System.Console.WriteLine(stream.Length);
```

출력

```text
1
```

### 실전 예제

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

출력

```text
3
```

<a id="structured-data"></a>

## 레코드와 JSON

경로 매개 변수 같은 작은 데이터 모델에는 레코드가 유용합니다. 역직렬화 뒤에는 `null`과 프로그램 규칙을 확인합니다. JSON 구조가 올바르더라도 값은 허용되지 않을 수 있습니다. [레코드와 JSON](KO-CSharp-Files-JSON)

### 짧은 예제

```csharp
// PROJECT-EXAMPLE
using System.Text.Json;

System.Console.WriteLine(JsonSerializer.Serialize(new { Count = 2 }));
```

출력

```text
{"Count":2}
```

### 실전 예제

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

출력

```text
east, 6
```
