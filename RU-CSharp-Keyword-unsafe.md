[Українська](CSharp-Keyword-unsafe) · [Русский](RU-CSharp-Keyword-unsafe) · [English](EN-CSharp-Keyword-unsafe) · [Deutsch](DE-CSharp-Keyword-unsafe) · [Français](FR-CSharp-Keyword-unsafe) · [Italiano](IT-CSharp-Keyword-unsafe) · [Español](ES-CSharp-Keyword-unsafe) · [繁體中文](ZH-TW-CSharp-Keyword-unsafe) · [日本語](JA-CSharp-Keyword-unsafe) · [한국어](KO-CSharp-Keyword-unsafe)

# C#: `unsafe`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Позволяет pointer-синтаксис в определенной области. Компиляция обычного проекта требует AllowUnsafeBlocks.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
unsafe
{
    int value = 3;
    int* pointer = &value;
    *pointer = 7;
    System.Console.WriteLine(value);
}
```

В проекте включите `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>`. Указатель действителен только в показанной области.

Результат:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
unsafe { Type* pointer = ...; }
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
        int[] values = [2, 4, 6];
        unsafe { fixed (int* pointer = values) { pointer[1] = 9; Console.WriteLine(*(pointer + 1)); Console.WriteLine(sizeof(long)); } }
        Console.WriteLine(values[1]);
    }
}
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/unsafe).
