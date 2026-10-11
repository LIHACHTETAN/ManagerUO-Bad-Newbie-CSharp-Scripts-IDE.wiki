[Українська](CSharp-Keyword-stackalloc) · [Русский](RU-CSharp-Keyword-stackalloc) · [English](EN-CSharp-Keyword-stackalloc) · [Deutsch](DE-CSharp-Keyword-stackalloc) · [Français](FR-CSharp-Keyword-stackalloc) · [Italiano](IT-CSharp-Keyword-stackalloc) · [Español](ES-CSharp-Keyword-stackalloc) · [繁體中文](ZH-TW-CSharp-Keyword-stackalloc) · [日本語](JA-CSharp-Keyword-stackalloc) · [한국어](KO-CSharp-Keyword-stackalloc)

# C#: `stackalloc`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Выделяет буфер в стеке текущего вызова; разрешает pointer или Span-форму. Объем буфера должен быть ограничен.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Span<int> values = stackalloc int[] { 2, 3 };
System.Console.WriteLine(values[0] + values[1]);
```

Результат:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
Span<int> values = stackalloc int[3];
```

В .csproj задайте <AllowUnsafeBlocks>true</AllowUnsafeBlocks>. Для managed-данных обычно проще работать через Span<T> без сырых указателей.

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
        unsafe { int* values = stackalloc int[2]; values[0] = 3; values[1] = 7; Console.WriteLine(values[0] + values[1]); Console.WriteLine(sizeof(int)); }
    }
}
```

## Пример 2: другая практическая форма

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
        Span<int> values = stackalloc int[3];
        values[0] = 2; values[1] = 4; values[2] = 8;
        int sum = 0; foreach (int value in values) sum += value;
        Console.WriteLine(sum);
    }
}
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/stackalloc).
