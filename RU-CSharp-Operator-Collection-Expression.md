[Українська](CSharp-Operator-Collection-Expression) · [Русский](RU-CSharp-Operator-Collection-Expression) · [English](EN-CSharp-Operator-Collection-Expression) · [Deutsch](DE-CSharp-Operator-Collection-Expression) · [Français](FR-CSharp-Operator-Collection-Expression) · [Italiano](IT-CSharp-Operator-Collection-Expression) · [Español](ES-CSharp-Operator-Collection-Expression) · [繁體中文](ZH-TW-CSharp-Operator-Collection-Expression) · [日本語](JA-CSharp-Operator-Collection-Expression) · [한국어](KO-CSharp-Operator-Collection-Expression)

# Коллекции и spread

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Collection expression требует целевого типа; spread добавляет элементы другой последовательности. Не следует путать spread с range.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int[] first = [1, 2];
int[] all = [.. first, 3];
System.Console.WriteLine(string.Join(",", all));
```

Результат:

```text
1,2,3
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
int[] values = [1, ..other, 5];
```

## Приклад 1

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
        int[] middle = [2, 3];
        int[] values = [1, ..middle, 4];
        Console.WriteLine(string.Join(",", values));
    }
}
```

## Приклад 2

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
        List<string> names = ["ore", "wood"];
        List<string> all = [..names, "food"];
        Console.WriteLine(all.Count);
    }
}
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/collection-expressions).
