[Українська](CSharp-Practical-Guide) · [Русский](RU-CSharp-Practical-Guide) · [English](EN-CSharp-Practical-Guide) · [Deutsch](DE-CSharp-Practical-Guide) · [Français](FR-CSharp-Practical-Guide) · [Italiano](IT-CSharp-Practical-Guide) · [Español](ES-CSharp-Practical-Guide) · [繁體中文](ZH-TW-CSharp-Practical-Guide) · [日本語](JA-CSharp-Practical-Guide) · [한국어](KO-CSharp-Practical-Guide)

# Вибір конструкцій C# на практиці

[Практичний посібник](CSharp-Language-Manual) · [Можливості C# 14](CSharp-14-Examples) · [Ігровий API](Runtime-API-Alphabetical-Index)

Обирайте конструкцію за формою даних і життєвим циклом операції. Кожен приклад нижче запускається окремим файлом `.cs` у .NET 10. Ігрові виклики додавайте до `.csx` через API поточного сеансу.

- [Читання числа](CSharp-Practical-Guide#validated-input)
- [Вибір дії за станом](CSharp-Practical-Guide#state-pattern)
- [Набори та словники](CSharp-Practical-Guide#state-collections)
- [Знімок запиту LINQ](CSharp-Practical-Guide#query-snapshot)
- [Очікування, яке можна скасувати](CSharp-Practical-Guide#async-cancellation)
- [Володіння потоком](CSharp-Practical-Guide#resource-ownership)
- [Записи й JSON](CSharp-Practical-Guide#structured-data)

<a id="validated-input"></a>

## Читання числа

Застосовуйте `TryParse` до введення користувача й тексту з конфігурації. Вкажіть культуру для машинних даних. `checked` виявляє арифметичне переповнення, коли обрізання значення приховало б помилку. [Читання числа](CSharp-Conversions)

### Короткий приклад

```csharp
// PROJECT-EXAMPLE
if (int.TryParse("12", out int count))
    System.Console.WriteLine(count);
```

Вивід

```text
12
```

### Розгорнутий приклад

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

Вивід

```text
35
```

<a id="state-pattern"></a>

## Вибір дії за станом

Вираз `switch` зручно застосовувати, коли за станом треба повернути одне значення. Правила перевіряються за порядком. Якщо гілка змінює світ або виконує кілька дій, звичайний `if` чи оператор `switch` дає більше місця для явних перевірок. [Вибір дії за станом](CSharp-Patterns)

### Короткий приклад

```csharp
// PROJECT-EXAMPLE
int retries = 4;
string action = retries switch { >= 3 => "skip", _ => "try" };
System.Console.WriteLine(action);
```

Вивід

```text
skip
```

### Розгорнутий приклад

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

Вивід

```text
retry
```

<a id="state-collections"></a>

## Набори та словники

Використовуйте `HashSet<T>`, коли треба пам’ятати унікальні ідентифікатори. `Dictionary<TKey, TValue>` додає дані до кожного ключа. Для впорядкованої послідовності з повторами підійде `List<T>`. [Набори та словники](CSharp-Collections)

### Короткий приклад

```csharp
// PROJECT-EXAMPLE
using System.Collections.Generic;

var ids = new HashSet<int> { 2, 2, 3 };
System.Console.WriteLine(ids.Count);
```

Вивід

```text
2
```

### Розгорнутий приклад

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

Вивід

```text
2, 16
```

<a id="query-snapshot"></a>

## Знімок запиту LINQ

Запит `Where` читає джерело при кожному переборі. Викликайте `ToArray()`, коли наступні обчислення мають бачити один знімок. Для одноразового перебору проміжний масив зазвичай зайвий. [Знімок запиту LINQ](CSharp-LINQ)

### Короткий приклад

```csharp
// PROJECT-EXAMPLE
using System.Linq;

int[] snapshot = new[] { 2, 8 }.Where(n => n > 2).ToArray();
System.Console.WriteLine(snapshot[0]);
```

Вивід

```text
8
```

### Розгорнутий приклад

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

Вивід

```text
2, 3
```

<a id="async-cancellation"></a>

## Очікування, яке можна скасувати

Передавайте токен у власні асинхронні операції. Перехоплюйте скасування лише там, де можете завершити роботу коректно. Для затримки в ігровому `.csx` використовуйте штатний `WaitAsync`. [Очікування, яке можна скасувати](CSharp-Cancellation)

### Короткий приклад

```csharp
// PROJECT-EXAMPLE
await System.Threading.Tasks.Task.Delay(1);
System.Console.WriteLine("done");
```

Вивід

```text
done
```

### Розгорнутий приклад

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

Вивід

```text
cancelled
```

<a id="resource-ownership"></a>

## Володіння потоком

Оголошення `using var` звільняє об’єкт наприкінці області видимості. Якщо обгортка не володіє потоком, `leaveOpen: true` зберігає його відкритим після завершення запису. [Володіння потоком](CSharp-Resources)

### Короткий приклад

```csharp
// PROJECT-EXAMPLE
using var stream = new System.IO.MemoryStream();
stream.WriteByte(42);
System.Console.WriteLine(stream.Length);
```

Вивід

```text
1
```

### Розгорнутий приклад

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

Вивід

```text
3
```

<a id="structured-data"></a>

## Записи й JSON

Запис зручний для невеликих наборів даних, наприклад параметрів маршруту. Окремо перевіряйте `null` і правила даних після десеріалізації. Перетворення JSON у тип саме по собі не перевіряє дозволені значення. [Записи й JSON](CSharp-Files-JSON)

### Короткий приклад

```csharp
// PROJECT-EXAMPLE
using System.Text.Json;

System.Console.WriteLine(JsonSerializer.Serialize(new { Count = 2 }));
```

Вивід

```text
{"Count":2}
```

### Розгорнутий приклад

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

Вивід

```text
east, 6
```
