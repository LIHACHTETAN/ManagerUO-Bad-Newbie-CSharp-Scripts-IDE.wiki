[Українська](CSharp-Using-System-Diagnostics-SymbolStore) · [Русский](RU-CSharp-Using-System-Diagnostics-SymbolStore) · [English](EN-CSharp-Using-System-Diagnostics-SymbolStore) · [Deutsch](DE-CSharp-Using-System-Diagnostics-SymbolStore) · [Français](FR-CSharp-Using-System-Diagnostics-SymbolStore) · [Italiano](IT-CSharp-Using-System-Diagnostics-SymbolStore) · [Español](ES-CSharp-Using-System-Diagnostics-SymbolStore) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-SymbolStore) · [日本語](JA-CSharp-Using-System-Diagnostics-SymbolStore) · [한국어](KO-CSharp-Using-System-Diagnostics-SymbolStore)

# `using System.Diagnostics.SymbolStore;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Verträge und Tokentypen für Debugsymbolspeicher.

Beispieltyp `SymbolToken`.

## Wann verwenden

Übergib oder untersuche ein Metadaten-Symboltoken bei der Wartung alter Symbolwerkzeuge.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Diagnostics.SymbolStore;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Diagnostics.StackTrace.dll`, `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Diagnostics.StackTrace.dll`, `System.Private.CoreLib.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Diagnostics.SymbolStore;

System.Console.WriteLine(typeof(SymbolToken).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Diagnostics.SymbolStore;

var token = new SymbolToken(0x06000001);
Console.WriteLine($"0x{token.GetToken():X8}");
```

## Verwandte Themen

- [Microsoft Learn · System.Diagnostics.SymbolStore](https://learn.microsoft.com/dotnet/api/system.diagnostics.symbolstore?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.symbolstore?view=net-10.0`
