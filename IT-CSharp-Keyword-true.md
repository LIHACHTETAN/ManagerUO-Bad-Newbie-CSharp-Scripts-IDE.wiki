[Українська](CSharp-Keyword-true) · [Русский](RU-CSharp-Keyword-true) · [English](EN-CSharp-Keyword-true) · [Deutsch](DE-CSharp-Keyword-true) · [Français](FR-CSharp-Keyword-true) · [Italiano](IT-CSharp-Keyword-true) · [Español](ES-CSharp-Keyword-true) · [繁體中文](ZH-TW-CSharp-Keyword-true) · [日本語](JA-CSharp-Keyword-true) · [한국어](KO-CSharp-Keyword-true)

# C#: `true`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Un vero letterale booleano.

## Sintassi

```csharp
bool ready = true; bool stopped = false;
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
        bool ready = true; bool stopped = false;
        Console.WriteLine(ready && !stopped);
    }
}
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
        bool[] flags = [true, false, true];
        int enabled = flags.Count(value => value == true);
        Console.WriteLine(enabled);
    }
}
```

## Esempio 3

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
        Flag value = new(true);
        if (value) Console.WriteLine("Enabled");
    }
}
public readonly record struct Flag(bool Enabled) { public static bool operator true(Flag value) => value.Enabled; public static bool operator false(Flag value) => !value.Enabled; }
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool).
