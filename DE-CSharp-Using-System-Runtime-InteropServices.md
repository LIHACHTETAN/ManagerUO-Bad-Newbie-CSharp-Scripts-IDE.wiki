[Українська](CSharp-Using-System-Runtime-InteropServices) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices) · [English](EN-CSharp-Using-System-Runtime-InteropServices) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices) · [Français](FR-CSharp-Using-System-Runtime-InteropServices) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices) · [Español](ES-CSharp-Using-System-Runtime-InteropServices) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices)

# `using System.Runtime.InteropServices;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Meldet Plattformdetails und beschreibt die Interoperabilität zwischen verwaltetem und nativem Code.

Beispieltyp `RuntimeInformation`.

## Wann verwenden

Wählen Sie mit `RuntimeInformation.ProcessArchitecture` die zur Architektur des laufenden Prozesses passende native Bibliotheksversion.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.InteropServices;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Collections.Immutable.dll`, `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Text.Json.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Runtime.InteropServices;

System.Console.WriteLine(typeof(RuntimeInformation).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.InteropServices;
using System;

Console.WriteLine(RuntimeInformation.ProcessArchitecture);
```

## Verwandte Themen

- [Microsoft Learn · System.Runtime.InteropServices](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
