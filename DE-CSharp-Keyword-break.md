[Українська](CSharp-Keyword-break) · [Русский](RU-CSharp-Keyword-break) · [English](EN-CSharp-Keyword-break) · [Deutsch](DE-CSharp-Keyword-break) · [Français](FR-CSharp-Keyword-break) · [Italiano](IT-CSharp-Keyword-break) · [Español](ES-CSharp-Keyword-break) · [繁體中文](ZH-TW-CSharp-Keyword-break) · [日本語](JA-CSharp-Keyword-break) · [한국어](KO-CSharp-Keyword-break)

# C#: `break`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Beendet die nächste Schleife oder den nächstgelegenen Schalter. Schließt nicht die gesamte Methode ab.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
for (int i = 0; i < 5; i++)
{
    if (i == 2) break;
    System.Console.WriteLine(i);
}
```

Ergebnis:

```text
0
1
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
break;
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
        foreach (int value in new[] { 1, 3, 7, 9 }) { if (value > 5) break; Console.WriteLine(value); }
    }
}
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
        int state = 2;
        switch (state) { case 1: Console.WriteLine("A"); break; case 2: Console.WriteLine("B"); break; }
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/jump-statements#the-break-statement).
