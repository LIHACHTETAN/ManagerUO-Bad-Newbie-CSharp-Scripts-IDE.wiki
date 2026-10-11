[Українська](CSharp-Keyword-enum) · [Русский](RU-CSharp-Keyword-enum) · [English](EN-CSharp-Keyword-enum) · [Deutsch](DE-CSharp-Keyword-enum) · [Français](FR-CSharp-Keyword-enum) · [Italiano](IT-CSharp-Keyword-enum) · [Español](ES-CSharp-Keyword-enum) · [繁體中文](ZH-TW-CSharp-Keyword-enum) · [日本語](JA-CSharp-Keyword-enum) · [한국어](KO-CSharp-Keyword-enum)

# C#: `enum`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Оголошує іменовані цілочисельні значення. Flags описує незалежні біти, але не перевіряє допустимість значень автоматично.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
State state = State.Ready;
System.Console.WriteLine(state);
enum State { Idle, Ready }
```

Результат:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
enum State { Idle, Active }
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
        State state = State.Active;
        Console.WriteLine($"{state}:{(int)state}");
    }
}
public enum State : byte { Idle = 0, Active = 1 }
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
        Options options = Options.Read | Options.Write;
        Console.WriteLine(options.HasFlag(Options.Read));
    }
}
[Flags] public enum Options { None = 0, Read = 1, Write = 2 }
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/enum).
