[Українська](CSharp-Keyword-using) · [Русский](RU-CSharp-Keyword-using) · [English](EN-CSharp-Keyword-using) · [Deutsch](DE-CSharp-Keyword-using) · [Français](FR-CSharp-Keyword-using) · [Italiano](IT-CSharp-Keyword-using) · [Español](ES-CSharp-Keyword-using) · [繁體中文](ZH-TW-CSharp-Keyword-using) · [日本語](JA-CSharp-Keyword-using) · [한국어](KO-CSharp-Keyword-using)

# C#: `using`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Імпортує імена, задає псевдонім або керує IDisposable/IAsyncDisposable ресурсом. Імпорт сам не додає відсутню залежність.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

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

using declaration діє до кінця області видимості. Для .csx використовуйте using (...) { ... }, якщо верхньорівневе оголошення неоднозначне для скриптового синтаксису.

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
        await using var stream = new MemoryStream();
        await stream.WriteAsync(new byte[] { 1, 2, 3 });
        Console.WriteLine(stream.Length);
    }
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/using).
