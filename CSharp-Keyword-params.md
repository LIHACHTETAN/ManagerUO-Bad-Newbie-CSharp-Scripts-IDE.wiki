[Українська](CSharp-Keyword-params) · [Русский](RU-CSharp-Keyword-params) · [English](EN-CSharp-Keyword-params) · [Deutsch](DE-CSharp-Keyword-params) · [Français](FR-CSharp-Keyword-params) · [Italiano](IT-CSharp-Keyword-params) · [Español](ES-CSharp-Keyword-params) · [繁體中文](ZH-TW-CSharp-Keyword-params) · [日本語](JA-CSharp-Keyword-params) · [한국어](KO-CSharp-Keyword-params)

# C#: `params`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Дозволяє виклик із різною кількістю аргументів; передає масив або підтримувану collection-форму. Є останнім параметром методу.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int Sum(params int[] values)
{
    int total = 0;
    foreach (int value in values) total += value;
    return total;
}
System.Console.WriteLine(Sum(1, 2, 3));
```

Результат:

```text
6
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
Method(params int[] values) / Method(params ReadOnlySpan<int> values)
```

params collections доступні з C# 13. Масивна форма існує в попередніх версіях мови.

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
        Console.WriteLine(Numbers.Sum(1, 2, 3));
        Console.WriteLine(Numbers.Sum(new int[] { 4, 5 }));
    }
}
public static class Numbers { public static int Sum(params int[] values) => values.Sum(); }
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
        Console.WriteLine(Numbers.Sum(2, 4, 6));
    }
}
public static class Numbers { public static int Sum(params ReadOnlySpan<int> values) { int sum = 0; foreach (int value in values) sum += value; return sum; } }
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/method-parameters#params-modifier).
