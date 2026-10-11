[Українська](CSharp-Directive-Line) · [Русский](RU-CSharp-Directive-Line) · [English](EN-CSharp-Directive-Line) · [Deutsch](DE-CSharp-Directive-Line) · [Français](FR-CSharp-Directive-Line) · [Italiano](IT-CSharp-Directive-Line) · [Español](ES-CSharp-Directive-Line) · [繁體中文](ZH-TW-CSharp-Directive-Line) · [日本語](JA-CSharp-Directive-Line) · [한국어](KO-CSharp-Directive-Line)

# Anzeige der Ausgangspositionen

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Ändert die Zeilennummer und den Dateinamen in der Diagnose oder verbirgt den Abschnitt vor dem Debugger. Ändert nicht die ausgeführten Aktionen.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#line 100 "Original.cs"
System.Console.WriteLine("Mapped");
#line default
```

Ergebnis:

```text
Mapped
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
#line number "file" / #line hidden / #line default
```

## Beispiel 1

```csharp
#line 100 "Original.cs"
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
        Console.WriteLine("Mapped");
    }
}
```

## Beispiel 2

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
        #line hidden
        int value = 3;
        #line default
        Console.WriteLine(value);
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
