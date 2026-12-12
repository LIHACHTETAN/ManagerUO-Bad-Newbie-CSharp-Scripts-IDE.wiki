[Українська](CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [English](EN-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-JavaScript)

# `using System.Runtime.InteropServices.JavaScript;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Verbindet .NET und JavaScript in unterstützten Browser- und WebAssembly-Laufzeiten.

Beispieltyp `JSImportAttribute`.

## Wann verwenden

Versehen Sie die passende partielle Deklaration mit `JSImport`, um aus einer .NET-Browseranwendung eine Funktion eines importierten JavaScript-Moduls aufzurufen.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.InteropServices.JavaScript;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Runtime.InteropServices.JavaScript.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Runtime.InteropServices.JavaScript;

System.Console.WriteLine(typeof(JSImportAttribute).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.InteropServices.JavaScript;
using System;

Console.WriteLine(typeof(JSImportAttribute).Name);
```

## Verwandte Themen

- [Microsoft Learn · System.Runtime.InteropServices.JavaScript](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.javascript?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
