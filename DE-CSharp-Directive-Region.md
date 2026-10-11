[Українська](CSharp-Directive-Region) · [Русский](RU-CSharp-Directive-Region) · [English](EN-CSharp-Directive-Region) · [Deutsch](DE-CSharp-Directive-Region) · [Français](FR-CSharp-Directive-Region) · [Italiano](IT-CSharp-Directive-Region) · [Español](ES-CSharp-Directive-Region) · [繁體中文](ZH-TW-CSharp-Directive-Region) · [日本語](JA-CSharp-Directive-Region) · [한국어](KO-CSharp-Directive-Region)

# Codefaltung

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Zeigt Bereiche an, die der Editor ausblenden kann. Erstellt keinen neuen Bereich und hat keinen Einfluss auf das Laufzeitverhalten.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#region Report
int count = 3;
System.Console.WriteLine(count);
#endregion
```

Ergebnis:

```text
3
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
#region Name / #endregion
```

## Beispiel 1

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
        #region Report
        int count = 3;
        Console.WriteLine(count);
        #endregion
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
        Console.WriteLine(Reports.Format(5));
    }
}
public static class Reports {
#region Formatting
public static string Format(int count) => "Count=" + count;
#endregion
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
