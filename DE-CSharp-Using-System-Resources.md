[Українська](CSharp-Using-System-Resources) · [Русский](RU-CSharp-Using-System-Resources) · [English](EN-CSharp-Using-System-Resources) · [Deutsch](DE-CSharp-Using-System-Resources) · [Français](FR-CSharp-Using-System-Resources) · [Italiano](IT-CSharp-Using-System-Resources) · [Español](ES-CSharp-Using-System-Resources) · [繁體中文](ZH-TW-CSharp-Using-System-Resources) · [日本語](JA-CSharp-Using-System-Resources) · [한국어](KO-CSharp-Using-System-Resources)

# `using System.Resources;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Liest, schreibt und wählt lokalisierte kompilierte Ressourcen aus.

Beispieltyp `ResourceWriter`.

## Wann verwenden

Erzeugen Sie mit `ResourceWriter` binäre `.resources`-Daten aus Schlüssel-Wert-Paaren, etwa Oberflächentexten.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Resources;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`, `System.Resources.Writer.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`, `System.Resources.Writer.dll`, `System.Runtime.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Resources;

System.Console.WriteLine(typeof(ResourceWriter).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Resources;
using System;

using var data = new System.IO.MemoryStream();
using var writer = new ResourceWriter(data);
writer.AddResource("Message", "Ready");
writer.Generate();
Console.WriteLine(data.Length > 0);
```

## Verwandte Themen

- [Microsoft Learn · System.Resources](https://learn.microsoft.com/dotnet/api/system.resources?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
