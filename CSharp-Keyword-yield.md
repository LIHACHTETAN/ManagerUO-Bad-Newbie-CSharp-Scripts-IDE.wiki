[Українська](CSharp-Keyword-yield) · [Русский](RU-CSharp-Keyword-yield) · [English](EN-CSharp-Keyword-yield) · [Deutsch](DE-CSharp-Keyword-yield) · [Français](FR-CSharp-Keyword-yield) · [Italiano](IT-CSharp-Keyword-yield) · [Español](ES-CSharp-Keyword-yield) · [繁體中文](ZH-TW-CSharp-Keyword-yield) · [日本語](JA-CSharp-Keyword-yield) · [한국어](KO-CSharp-Keyword-yield)

# C#: `yield`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Створює iterator-метод: yield return видає наступний елемент; yield break завершує послідовність. Код виконується під час перебору.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Collections.Generic.IEnumerable<int> Numbers()
{
    yield return 1;
    yield return 2;
}
foreach (int value in Numbers()) System.Console.WriteLine(value);
```

Результат:

```text
1
2
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
yield return expression; / yield break;
```

## Приклад 1: базова форма

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        foreach (int value in Sequences.Count(3)) Console.WriteLine(value);
    }
}
public static class Sequences { public static IEnumerable<int> Count(int count) { for (int i = 0; i < count; i++) yield return i; yield break; } }
```

## Приклад 2: інша практична форма

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        await foreach (int value in Sequences.CountAsync(3)) Console.WriteLine(value);
    }
}
public static class Sequences { public static async IAsyncEnumerable<int> CountAsync(int count) { for (int i = 0; i < count; i++) { await Task.Delay(1); yield return i; } } }
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/yield).
