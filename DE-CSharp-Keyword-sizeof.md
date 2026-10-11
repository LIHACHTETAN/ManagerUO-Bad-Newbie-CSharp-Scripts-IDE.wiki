[Українська](CSharp-Keyword-sizeof) · [Русский](RU-CSharp-Keyword-sizeof) · [English](EN-CSharp-Keyword-sizeof) · [Deutsch](DE-CSharp-Keyword-sizeof) · [Français](FR-CSharp-Keyword-sizeof) · [Italiano](IT-CSharp-Keyword-sizeof) · [Español](ES-CSharp-Keyword-sizeof) · [繁體中文](ZH-TW-CSharp-Keyword-sizeof) · [日本語](JA-CSharp-Keyword-sizeof) · [한국어](KO-CSharp-Keyword-sizeof)

# C#: `sizeof`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Gibt die Größe des nicht verwalteten Typs in Bytes zurück. Für bestimmte Grundelemente ist kein unsicherer Kontext erforderlich.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(sizeof(int));
```

Ergebnis:

```text
4
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
sizeof(Type)
```

Stellen Sie in .csproj <AllowUnsafeBlocks>true</AllowUnsafeBlocks> ein. Bei verwalteten Daten ist es normalerweise einfacher, Span<T> ohne Rohzeiger zu verarbeiten.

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
        unsafe { int* values = stackalloc int[2]; values[0] = 3; values[1] = 7; Console.WriteLine(values[0] + values[1]); Console.WriteLine(sizeof(int)); }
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
        int[] values = [2, 4, 6];
        unsafe { fixed (int* pointer = values) { pointer[1] = 9; Console.WriteLine(*(pointer + 1)); Console.WriteLine(sizeof(long)); } }
        Console.WriteLine(values[1]);
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/sizeof).
