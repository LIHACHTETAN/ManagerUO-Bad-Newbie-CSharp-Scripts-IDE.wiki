[Українська](CSharp-Keyword-default) · [Русский](RU-CSharp-Keyword-default) · [English](EN-CSharp-Keyword-default) · [Deutsch](DE-CSharp-Keyword-default) · [Français](FR-CSharp-Keyword-default) · [Italiano](IT-CSharp-Keyword-default) · [Español](ES-CSharp-Keyword-default) · [繁體中文](ZH-TW-CSharp-Keyword-default) · [日本語](JA-CSharp-Keyword-default) · [한국어](KO-CSharp-Keyword-default)

# C#: `default`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Specifica il valore iniziale del tipo, del ramo dell'interruttore di fallback o dell'implementazione del metodo di interfaccia.

## Sintassi

```csharp
default(T) / default / default:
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
        int count = default;
        string? name = default(string);
        Console.WriteLine($"{count}:{name is null}");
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
        int state = 9;
        switch (state) { case 1: Console.WriteLine("Known"); break; default: Console.WriteLine("Unknown"); break; }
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
        IReport report = new Report();
        Console.WriteLine(report.Text());
    }
}
public interface IReport { string Text() => "default implementation"; }
public class Report : IReport { }
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/default).
