[Українська](CSharp-Keyword-explicit) · [Русский](RU-CSharp-Keyword-explicit) · [English](EN-CSharp-Keyword-explicit) · [Deutsch](DE-CSharp-Keyword-explicit) · [Français](FR-CSharp-Keyword-explicit) · [Italiano](IT-CSharp-Keyword-explicit) · [Español](ES-CSharp-Keyword-explicit) · [繁體中文](ZH-TW-CSharp-Keyword-explicit) · [日本語](JA-CSharp-Keyword-explicit) · [한국어](KO-CSharp-Keyword-explicit)

# C#: `explicit`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Dichiara una trasformazione personalizzata che richiede un cast esplicito; potrebbe perdere dati o verificare l'accesso.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
Count count = (Count)7;
System.Console.WriteLine(count.Value);
readonly record struct Count(int Value)
{
    public static explicit operator Count(int value) => new(value);
}
```

Risultato:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
public static explicit operator Target(Source value) => ...;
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
        Distance distance = 12;
        Console.WriteLine((int)distance);
    }
}
public readonly record struct Distance(int Value) { public static implicit operator Distance(int value) => new(value); public static explicit operator int(Distance value) => value.Value; }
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
        Label label = "ore";
        Console.WriteLine((string)label);
    }
}
public readonly record struct Label(string Text) { public static implicit operator Label(string text) => new(text); public static explicit operator string(Label label) => label.Text; }
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/user-defined-conversion-operators).
