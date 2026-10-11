[Українська](CSharp-Keyword-enum) · [Русский](RU-CSharp-Keyword-enum) · [English](EN-CSharp-Keyword-enum) · [Deutsch](DE-CSharp-Keyword-enum) · [Français](FR-CSharp-Keyword-enum) · [Italiano](IT-CSharp-Keyword-enum) · [Español](ES-CSharp-Keyword-enum) · [繁體中文](ZH-TW-CSharp-Keyword-enum) · [日本語](JA-CSharp-Keyword-enum) · [한국어](KO-CSharp-Keyword-enum)

# C#: `enum`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Deklarieren Sie benannte Ganzzahlwerte. Flags beschreiben unabhängige Bits, prüfen jedoch nicht automatisch, ob die Werte gültig sind.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
State state = State.Ready;
System.Console.WriteLine(state);
enum State { Idle, Ready }
```

Ergebnis:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
enum State { Idle, Active }
```

## Beispiel 1: Grundform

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

## Beispiel 2: eine weitere praktische Form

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

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/enum).
