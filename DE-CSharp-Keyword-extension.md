[Українська](CSharp-Keyword-extension) · [Русский](RU-CSharp-Keyword-extension) · [English](EN-CSharp-Keyword-extension) · [Deutsch](DE-CSharp-Keyword-extension) · [Français](FR-CSharp-Keyword-extension) · [Italiano](IT-CSharp-Keyword-extension) · [Español](ES-CSharp-Keyword-extension) · [繁體中文](ZH-TW-CSharp-Keyword-extension) · [日本語](JA-CSharp-Keyword-extension) · [한국어](KO-CSharp-Keyword-extension)

# C#: `extension`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Deklariert einen Erweiterungsblock: Methoden, Eigenschaften und andere unterstützte Mitglieder für einen vorhandenen Typ.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine("ore".Size);
static class TextTools
{
    extension(string text) { public int Size => text.Length; }
}
```

Ergebnis:

```text
3
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
extension(Type receiver) { public ReturnType Member ... }
```

Erweiterungsblockform zu C# 14 hinzugefügt. Auch die klassische Erweiterungsmethode mit diesem Parameter behält ihre Gültigkeit.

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
        Console.WriteLine("ore".Size);
    }
}
public static class TextTools { extension(string text) { public int Size => text.Length; } }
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
        Console.WriteLine((12).IsEven());
    }
}
public static class NumberTools { extension(int value) { public bool IsEven() => value % 2 == 0; } }
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/extension).
