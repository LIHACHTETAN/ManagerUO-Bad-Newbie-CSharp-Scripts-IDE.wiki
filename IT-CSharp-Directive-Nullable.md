[Українська](CSharp-Directive-Nullable) · [Русский](RU-CSharp-Directive-Nullable) · [English](EN-CSharp-Directive-Nullable) · [Deutsch](DE-CSharp-Directive-Nullable) · [Français](FR-CSharp-Directive-Nullable) · [Italiano](IT-CSharp-Directive-Nullable) · [Español](ES-CSharp-Directive-Nullable) · [繁體中文](ZH-TW-CSharp-Directive-Nullable) · [日本語](JA-CSharp-Directive-Nullable) · [한국어](KO-CSharp-Directive-Nullable)

# Contesto nullable

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Gestisce annotazioni nullable e avvisi nullable. Non inserisce controlli null automatici in fase di esecuzione.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#nullable enable
string? name = null;
System.Console.WriteLine(name ?? "Unknown");
```

Risultato:

```text
Unknown
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
#nullable enable / disable / restore / enable warnings / enable annotations
```

## Esempio 1

```csharp
#nullable enable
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
        string? name = null;
        Console.WriteLine(name ?? "Unknown");
    }
}
```

## Esempio 2

```csharp
#nullable enable annotations
#nullable enable warnings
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
        string? text = "ore";
        if (text is not null) Console.WriteLine(text.Length);
    }
}
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
