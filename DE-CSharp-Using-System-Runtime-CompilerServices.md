[Українська](CSharp-Using-System-Runtime-CompilerServices) · [Русский](RU-CSharp-Using-System-Runtime-CompilerServices) · [English](EN-CSharp-Using-System-Runtime-CompilerServices) · [Deutsch](DE-CSharp-Using-System-Runtime-CompilerServices) · [Français](FR-CSharp-Using-System-Runtime-CompilerServices) · [Italiano](IT-CSharp-Using-System-Runtime-CompilerServices) · [Español](ES-CSharp-Using-System-Runtime-CompilerServices) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-CompilerServices) · [日本語](JA-CSharp-Using-System-Runtime-CompilerServices) · [한국어](KO-CSharp-Using-System-Runtime-CompilerServices)

# `using System.Runtime.CompilerServices;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Stellt Attribute und Hilfsfunktionen für Compiler und Laufzeit bereit.

Beispieltyp `CallerMemberNameAttribute`.

## Wann verwenden

Setzen Sie `[CallerMemberName]` auf einen optionalen Parameter, wenn eine Protokollfunktion automatisch den Namen des aufrufenden Members erhalten soll.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.CompilerServices;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Linq.Expressions.dll`, `System.Private.CoreLib.dll`, `System.Runtime.CompilerServices.VisualC.dll`, `System.Runtime.InteropServices.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Diagnostics.Contracts.dll`, `System.Linq.Expressions.dll`, `System.Private.CoreLib.dll`, `System.Runtime.CompilerServices.VisualC.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Runtime.CompilerServices;

System.Console.WriteLine(typeof(CallerMemberNameAttribute).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.CompilerServices;
using System;

void ShowCaller([CallerMemberName] string caller = "") => Console.WriteLine(caller);
void Update() => ShowCaller();
Update();
```

## Verwandte Themen

- [Microsoft Learn · System.Runtime.CompilerServices](https://learn.microsoft.com/dotnet/api/system.runtime.compilerservices?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
