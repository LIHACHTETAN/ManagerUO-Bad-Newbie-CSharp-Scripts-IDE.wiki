[Українська](CSharp-Keyword-global) · [Русский](RU-CSharp-Keyword-global) · [English](EN-CSharp-Keyword-global) · [Deutsch](DE-CSharp-Keyword-global) · [Français](FR-CSharp-Keyword-global) · [Italiano](IT-CSharp-Keyword-global) · [Español](ES-CSharp-Keyword-global) · [繁體中文](ZH-TW-CSharp-Keyword-global) · [日本語](JA-CSharp-Keyword-global) · [한국어](KO-CSharp-Keyword-global)

# C#: `global`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Der global::-Qualifizierer startet die Suche im Root-Namespace; global using importiert Namen in alle Projektdateien.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
global::System.Console.WriteLine("Root namespace");
```

Ergebnis:

```text
Root namespace
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
global::System.Console / global using Namespace;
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
        global::System.Console.WriteLine("Root namespace");
    }
}
```

## Beispiel 2: eine weitere praktische Form

```csharp
global using System;
public static class Program { public static void Main() { Console.WriteLine("Shared import"); } }
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/namespace-alias-qualifier).
