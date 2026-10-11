[Українська](CSharp-Keyword-global) · [Русский](RU-CSharp-Keyword-global) · [English](EN-CSharp-Keyword-global) · [Deutsch](DE-CSharp-Keyword-global) · [Français](FR-CSharp-Keyword-global) · [Italiano](IT-CSharp-Keyword-global) · [Español](ES-CSharp-Keyword-global) · [繁體中文](ZH-TW-CSharp-Keyword-global) · [日本語](JA-CSharp-Keyword-global) · [한국어](KO-CSharp-Keyword-global)

# C#: `global`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Il qualificatore global:: avvia la ricerca dallo spazio dei nomi root; globale utilizzando i nomi delle importazioni in tutti i file di progetto.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
global::System.Console.WriteLine("Root namespace");
```

Risultato:

```text
Root namespace
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
global::System.Console / global using Namespace;
```

## Esempio 1: forma base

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

## Esempio 2: un'altra forma pratica

```csharp
global using System;
public static class Program { public static void Main() { Console.WriteLine("Shared import"); } }
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/namespace-alias-qualifier).
