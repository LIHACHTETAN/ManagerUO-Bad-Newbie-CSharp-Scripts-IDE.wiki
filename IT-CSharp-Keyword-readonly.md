[Українська](CSharp-Keyword-readonly) · [Русский](RU-CSharp-Keyword-readonly) · [English](EN-CSharp-Keyword-readonly) · [Deutsch](DE-CSharp-Keyword-readonly) · [Français](FR-CSharp-Keyword-readonly) · [Italiano](IT-CSharp-Keyword-readonly) · [Español](ES-CSharp-Keyword-readonly) · [繁體中文](ZH-TW-CSharp-Keyword-readonly) · [日本語](JA-CSharp-Keyword-readonly) · [한국어](KO-CSharp-Keyword-readonly)

# C#: `readonly`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Proibisce la sostituzione del campo dopo l'inizializzazione o il costruttore; descrive anche strutture immutabili e accesso ai riferimenti di sola lettura.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(new Item(7).Count);
class Item { public readonly int Count; public Item(int count) { Count = count; } }
```

Risultato:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
readonly Type field; / readonly struct Type / ref readonly Type
```

un riferimento di sola lettura a una lista non rende immutabili gli elementi della lista. Per const, il valore deve essere noto in fase di compilazione.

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
        Settings settings = new("profile");
        Console.WriteLine(settings.Name);
    }
}
public class Settings(string name) { public readonly string Name = name; }
```

## Esempio 2: un'altra forma pratica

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
        Position position = new(2, 3);
        Console.WriteLine(position.Sum);
    }
}
public readonly struct Position(int x, int y) { public int X { get; } = x; public int Y { get; } = y; public int Sum => X + Y; }
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/readonly).
