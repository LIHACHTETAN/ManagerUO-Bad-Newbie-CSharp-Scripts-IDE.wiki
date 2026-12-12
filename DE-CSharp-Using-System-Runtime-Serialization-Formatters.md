[Українська](CSharp-Using-System-Runtime-Serialization-Formatters) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-Formatters) · [English](EN-CSharp-Using-System-Runtime-Serialization-Formatters) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-Formatters) · [Français](FR-CSharp-Using-System-Runtime-Serialization-Formatters) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-Formatters) · [Español](ES-CSharp-Using-System-Runtime-Serialization-Formatters) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-Formatters) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-Formatters) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-Formatters)

# `using System.Runtime.Serialization.Formatters;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Enthält Kompatibilitäts-Enumerationen aus älteren Formatierer-APIs.

Beispieltyp `TypeFilterLevel`.

## Wann verwenden

Ordnen Sie `TypeFilterLevel` bei der Migration von Altdaten der früheren Formatierer-Konfiguration zu.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.Serialization.Formatters;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Runtime.Serialization.Formatters.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Runtime.Serialization.Formatters.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Runtime.Serialization.Formatters;

System.Console.WriteLine(typeof(TypeFilterLevel).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.Serialization.Formatters;
using System;

Console.WriteLine(typeof(TypeFilterLevel).Name);
```

## Verwandte Themen

- [Microsoft Learn · System.Runtime.Serialization.Formatters](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.formatters?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
