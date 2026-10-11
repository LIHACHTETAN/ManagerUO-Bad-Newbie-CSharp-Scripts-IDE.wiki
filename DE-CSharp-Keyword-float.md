[Українська](CSharp-Keyword-float) · [Русский](RU-CSharp-Keyword-float) · [English](EN-CSharp-Keyword-float) · [Deutsch](DE-CSharp-Keyword-float) · [Français](FR-CSharp-Keyword-float) · [Italiano](IT-CSharp-Keyword-float) · [Español](ES-CSharp-Keyword-float) · [繁體中文](ZH-TW-CSharp-Keyword-float) · [日本語](JA-CSharp-Keyword-float) · [한국어](KO-CSharp-Keyword-float)

# C#: `float`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

32-Bit-Gleitkomma-Binärzahl; Näherungsrechnung.

## Syntax

```csharp
float value = 12.5F;
```

Der Typ der Variablen bestimmt den Bereich und die Regeln der Arithmetik. Um den Überlauf von Ganzzahlen zu überprüfen, verwenden Sie geprüft; für die Textkonvertierung – TryParse.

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
        float first = 12.5F;
        float second = 2;
        Console.WriteLine(first + second);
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
        float[] values = [12.5F, 2, 3];
        foreach (float value in values) Console.WriteLine(value);
        Console.WriteLine(float.MaxValue);
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types).
