[Українська](CSharp-Keyword-using) · [Русский](RU-CSharp-Keyword-using) · [English](EN-CSharp-Keyword-using) · [Deutsch](DE-CSharp-Keyword-using) · [Français](FR-CSharp-Keyword-using) · [Italiano](IT-CSharp-Keyword-using) · [Español](ES-CSharp-Keyword-using) · [繁體中文](ZH-TW-CSharp-Keyword-using) · [日本語](JA-CSharp-Keyword-using) · [한국어](KO-CSharp-Keyword-using)

# C#: `using`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Импортирует имена, задает псевдоним или управляет IDisposable/IAsyncDisposable ресурсом. Импорт сам не прибавляет отсутствующую зависимость.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
using System;
using (var stream = new System.IO.MemoryStream())
{
    stream.WriteByte(65);
    Console.WriteLine(stream.Length);
}
```

Результат:

```text
1
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
using Namespace; / using Alias = Type; / using var resource = ...; / await using ...;
```

using declaration действует до конца области видимости. Для .csx используйте using (...) { ... }, если верхнеуровневое объявление неоднозначно для скриптового синтаксиса.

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
        using var stream = new MemoryStream();
        stream.WriteByte(65);
        Console.WriteLine(stream.Length);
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
        await using var stream = new MemoryStream();
        await stream.WriteAsync(new byte[] { 1, 2, 3 });
        Console.WriteLine(stream.Length);
    }
}
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/using).
