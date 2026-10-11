[Українська](CSharp-Operator-Lambda) · [Русский](RU-CSharp-Operator-Lambda) · [English](EN-CSharp-Operator-Lambda) · [Deutsch](DE-CSharp-Operator-Lambda) · [Français](FR-CSharp-Operator-Lambda) · [Italiano](IT-CSharp-Operator-Lambda) · [Español](ES-CSharp-Operator-Lambda) · [繁體中文](ZH-TW-CSharp-Operator-Lambda) · [日本語](JA-CSharp-Operator-Lambda) · [한국어](KO-CSharp-Operator-Lambda)

# Expressions lambda et expressions corporelles

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Déclare une fonction anonyme ou un membre concis au corps d'expression. Les paramètres et le type de résultat sont déduits du contexte lorsque cela est possible.

## Syntaxe

```csharp
value => expression / (left, right) => { ... }
```

## Exemple 1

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
        Func<int, int> square = value => value * value;
        Console.WriteLine(square(4));
    }
}
```

## Exemple 2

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
        int offset = 3;
        Func<int, int> adjusted = value => { int result = value + offset; return result; };
        Console.WriteLine(adjusted(5));
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions).
