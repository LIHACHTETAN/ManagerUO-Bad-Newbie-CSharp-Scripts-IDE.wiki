[Українська](CSharp-Using-System-Runtime-InteropServices-Swift) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-Swift) · [English](EN-CSharp-Using-System-Runtime-InteropServices-Swift) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-Swift) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-Swift) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-Swift) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-Swift) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-Swift) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-Swift) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-Swift)

# `using System.Runtime.InteropServices.Swift;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Modelliert Werte, die gemäß der Swift-Aufrufkonvention übergeben werden.

Beispieltyp `SwiftError`.

## Wann verwenden

Verwenden Sie `SwiftError`, wenn eine native Deklaration an der Swift-ABI-Grenze Swifts Fehlerparameter abbilden muss.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.InteropServices.Swift;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Runtime.InteropServices.Swift;

System.Console.WriteLine(typeof(SwiftError).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.InteropServices.Swift;
using System;

Console.WriteLine(typeof(SwiftError).IsValueType);
```

## Verwandte Themen

- [Microsoft Learn · System.Runtime.InteropServices.Swift](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.swift?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
