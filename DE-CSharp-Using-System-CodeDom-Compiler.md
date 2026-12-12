[Українська](CSharp-Using-System-CodeDom-Compiler) · [Русский](RU-CSharp-Using-System-CodeDom-Compiler) · [English](EN-CSharp-Using-System-CodeDom-Compiler) · [Deutsch](DE-CSharp-Using-System-CodeDom-Compiler) · [Français](FR-CSharp-Using-System-CodeDom-Compiler) · [Italiano](IT-CSharp-Using-System-CodeDom-Compiler) · [Español](ES-CSharp-Using-System-CodeDom-Compiler) · [繁體中文](ZH-TW-CSharp-Using-System-CodeDom-Compiler) · [日本語](JA-CSharp-Using-System-CodeDom-Compiler) · [한국어](KO-CSharp-Using-System-CodeDom-Compiler)

# `using System.CodeDom.Compiler;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Metadaten und Werkzeugtypen für Quellcodegeneratoren. GeneratedCodeAttribute gehört zur Laufzeitbibliothek.

Beispieltyp `GeneratedCodeAttribute`.

## Wann verwenden

Gib den Namen und die Version des Generators in generierten Deklarationen an.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.CodeDom.Compiler;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.CodeDom.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Kurzes Beispiel · .cs

```csharp
using System.CodeDom.Compiler;

System.Console.WriteLine(typeof(GeneratedCodeAttribute).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.CodeDom.Compiler;

var origin = new GeneratedCodeAttribute("ExampleGenerator", "1.0");
Console.WriteLine(origin.Tool);
```

## Verwandte Themen

- [Microsoft Learn · System.CodeDom.Compiler](https://learn.microsoft.com/dotnet/api/system.codedom.compiler?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.codedom.compiler?view=net-10.0`
