[Українська](CSharp-Using-System-Linq-Expressions-Interpreter) · [Русский](RU-CSharp-Using-System-Linq-Expressions-Interpreter) · [English](EN-CSharp-Using-System-Linq-Expressions-Interpreter) · [Deutsch](DE-CSharp-Using-System-Linq-Expressions-Interpreter) · [Français](FR-CSharp-Using-System-Linq-Expressions-Interpreter) · [Italiano](IT-CSharp-Using-System-Linq-Expressions-Interpreter) · [Español](ES-CSharp-Using-System-Linq-Expressions-Interpreter) · [繁體中文](ZH-TW-CSharp-Using-System-Linq-Expressions-Interpreter) · [日本語](JA-CSharp-Using-System-Linq-Expressions-Interpreter) · [한국어](KO-CSharp-Using-System-Linq-Expressions-Interpreter)

# `using System.Linq.Expressions.Interpreter;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Enthält die Infrastruktur des Interpreters für Ausdrucksbäume.

Beispieltyp `LightLambda`.

## Wann verwenden

Bei eingeschränkter Codegenerierung können Sie einen kompatiblen Ausdrucksbaum mit `Compile(preferInterpretation: true)` verarbeiten und das Verhalten in der Ziellaufzeit prüfen.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Linq.Expressions.Interpreter;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Linq.Expressions.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Linq.Expressions.Interpreter;

System.Console.WriteLine(typeof(LightLambda).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Linq.Expressions.Interpreter;
using System;

System.Linq.Expressions.Expression<Func<int>> expr = () => 6 * 7;
Console.WriteLine(expr.Compile(preferInterpretation: true)());
```

## Verwandte Themen

- [Microsoft Learn · System.Linq.Expressions.Interpreter](https://learn.microsoft.com/dotnet/api/system.linq.expressions.interpreter?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
