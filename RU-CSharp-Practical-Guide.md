[Українська](CSharp-Practical-Guide) · [Русский](RU-CSharp-Practical-Guide) · [English](EN-CSharp-Practical-Guide) · [Deutsch](DE-CSharp-Practical-Guide) · [Français](FR-CSharp-Practical-Guide) · [Italiano](IT-CSharp-Practical-Guide) · [Español](ES-CSharp-Practical-Guide) · [繁體中文](ZH-TW-CSharp-Practical-Guide) · [日本語](JA-CSharp-Practical-Guide) · [한국어](KO-CSharp-Practical-Guide)

# Как выбирать конструкции C#

[Практическое руководство](RU-CSharp-Language-Manual) · [Возможности C# 14](RU-CSharp-14-Examples) · [Игровой API](RU-Runtime-API-Alphabetical-Index)

Выбирайте конструкцию по форме данных и по тому, сколько длится операция. Каждый пример ниже запускается отдельным файлом `.cs` в .NET 10. Для игровых действий используйте API текущего сеанса в `.csx`.

- [Чтение числа](RU-CSharp-Practical-Guide#validated-input)
- [Выбор действия по состоянию](RU-CSharp-Practical-Guide#state-pattern)
- [Множества и словари](RU-CSharp-Practical-Guide#state-collections)
- [Снимок запроса LINQ](RU-CSharp-Practical-Guide#query-snapshot)
- [Ожидание с отменой](RU-CSharp-Practical-Guide#async-cancellation)
- [Владение потоком](RU-CSharp-Practical-Guide#resource-ownership)
- [Записи и JSON](RU-CSharp-Practical-Guide#structured-data)

<a id="validated-input"></a>

## Чтение числа

Используйте `TryParse` для полей настроек и пользовательского ввода. Для машинного формата явно задайте культуру. `checked` выявляет переполнение, если переход через границу типа мог бы скрыть ошибку. [Чтение числа](RU-CSharp-Conversions)

### Короткий пример

```csharp
// PROJECT-EXAMPLE
if (int.TryParse("12", out int count))
    System.Console.WriteLine(count);
```

Вывод

```text
12
```

### Развёрнутый пример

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

Вывод

```text
35
```

<a id="state-pattern"></a>

## Выбор действия по состоянию

Выражение `switch` удобно, когда состоянию соответствует один результат. Ветки проверяются по порядку. Если ветка делает несколько действий или меняет состояние игры, используйте `if` или оператор `switch` с явными проверками. [Выбор действия по состоянию](RU-CSharp-Patterns)

### Короткий пример

```csharp
// PROJECT-EXAMPLE
int retries = 4;
string action = retries switch { >= 3 => "skip", _ => "try" };
System.Console.WriteLine(action);
```

Вывод

```text
skip
```

### Развёрнутый пример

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

Вывод

```text
retry
```

<a id="state-collections"></a>

## Множества и словари

Используйте `HashSet<T>`, чтобы проверять принадлежность и хранить уникальные ID. `Dictionary<TKey, TValue>` связывает значение с ключом. Для упорядоченных данных, где допустимы повторы, подходит `List<T>`. [Множества и словари](RU-CSharp-Collections)

### Короткий пример

```csharp
// PROJECT-EXAMPLE
using System.Collections.Generic;

var ids = new HashSet<int> { 2, 2, 3 };
System.Console.WriteLine(ids.Count);
```

Вывод

```text
2
```

### Развёрнутый пример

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

Вывод

```text
2, 16
```

<a id="query-snapshot"></a>

## Снимок запроса LINQ

Запрос `Where` читает источник при каждом переборе. Используйте `ToArray()`, когда дальнейший код должен видеть один снимок. Для единственного прохода по данным отдельный массив обычно лишний. [Снимок запроса LINQ](RU-CSharp-LINQ)

### Короткий пример

```csharp
// PROJECT-EXAMPLE
using System.Linq;

int[] snapshot = new[] { 2, 8 }.Where(n => n > 2).ToArray();
System.Console.WriteLine(snapshot[0]);
```

Вывод

```text
8
```

### Развёрнутый пример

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

Вывод

```text
2, 3
```

<a id="async-cancellation"></a>

## Ожидание с отменой

Передавайте токен в асинхронные операции, которые поддерживают отмену. Перехватывайте её там, где можно корректно завершить работу. Для задержки в игровом `.csx` используйте штатный `WaitAsync`. [Ожидание с отменой](RU-CSharp-Cancellation)

### Короткий пример

```csharp
// PROJECT-EXAMPLE
await System.Threading.Tasks.Task.Delay(1);
System.Console.WriteLine("done");
```

Вывод

```text
done
```

### Развёрнутый пример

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

Вывод

```text
cancelled
```

<a id="resource-ownership"></a>

## Владение потоком

Объявление `using var` освобождает ресурс в конце области видимости. Когда обёртка заимствует поток, `leaveOpen: true` оставляет исходный поток доступным после завершения записи. [Владение потоком](RU-CSharp-Resources)

### Короткий пример

```csharp
// PROJECT-EXAMPLE
using var stream = new System.IO.MemoryStream();
stream.WriteByte(42);
System.Console.WriteLine(stream.Length);
```

Вывод

```text
1
```

### Развёрнутый пример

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

Вывод

```text
3
```

<a id="structured-data"></a>

## Записи и JSON

Запись удобна для небольших моделей данных, например параметров маршрута. После десериализации проверяйте `null` и правила приложения. Структурно корректный JSON может содержать недопустимые значения. [Записи и JSON](RU-CSharp-Files-JSON)

### Короткий пример

```csharp
// PROJECT-EXAMPLE
using System.Text.Json;

System.Console.WriteLine(JsonSerializer.Serialize(new { Count = 2 }));
```

Вывод

```text
{"Count":2}
```

### Развёрнутый пример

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

Вывод

```text
east, 6
```
