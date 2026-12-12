[Українська](CSharp-Using-System-Runtime-Versioning) · [Русский](RU-CSharp-Using-System-Runtime-Versioning) · [English](EN-CSharp-Using-System-Runtime-Versioning) · [Deutsch](DE-CSharp-Using-System-Runtime-Versioning) · [Français](FR-CSharp-Using-System-Runtime-Versioning) · [Italiano](IT-CSharp-Using-System-Runtime-Versioning) · [Español](ES-CSharp-Using-System-Runtime-Versioning) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Versioning) · [日本語](JA-CSharp-Using-System-Runtime-Versioning) · [한국어](KO-CSharp-Using-System-Runtime-Versioning)

# `using System.Runtime.Versioning;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Kennzeichnet Zielframeworks, Plattformen und Kompatibilitätsanforderungen.

Beispieltyp `TargetFrameworkAttribute`.

## Wann verwenden

Lesen Sie mit `FrameworkName` die Zielframeworkfamilie und -version aus den Metadaten einer Assembly.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.Versioning;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Runtime.Versioning;

System.Console.WriteLine(typeof(TargetFrameworkAttribute).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.Versioning;
using System;

var framework = new FrameworkName(".NETCoreApp,Version=v10.0");
Console.WriteLine(framework.Version.Major);
```

## Verwandte Themen

- [Microsoft Learn · System.Runtime.Versioning](https://learn.microsoft.com/dotnet/api/system.runtime.versioning?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
