[Українська](CSharp-Using-System-Drawing-Configuration) · [Русский](RU-CSharp-Using-System-Drawing-Configuration) · [English](EN-CSharp-Using-System-Drawing-Configuration) · [Deutsch](DE-CSharp-Using-System-Drawing-Configuration) · [Français](FR-CSharp-Using-System-Drawing-Configuration) · [Italiano](IT-CSharp-Using-System-Drawing-Configuration) · [Español](ES-CSharp-Using-System-Drawing-Configuration) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Configuration) · [日本語](JA-CSharp-Using-System-Drawing-Configuration) · [한국어](KO-CSharp-Using-System-Drawing-Configuration)

# `using System.Drawing.Configuration;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Historische Konfigurationsmetadaten für System.Drawing.

Beispieltyp `SystemDrawingSection`.

## Wann verwenden

Identifiziere alte Zeicheneinstellungen bei der Portierung einer .NET-Framework-Anwendung und prüfe die benötigte Referenz.

## Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.Drawing.Configuration;`
- Assemblys `System.Configuration.ConfigurationManager.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Configuration.ConfigurationManager.dll`

## Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.Drawing.Configuration;

System.Console.WriteLine(typeof(SystemDrawingSection).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Drawing.Configuration;

Console.WriteLine(typeof(SystemDrawingSection).FullName);
```

## Verwandte Themen

- [Microsoft Learn · System.Drawing.Configuration](https://learn.microsoft.com/dotnet/api/system.drawing.configuration?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.configuration?view=dotnet-plat-ext-10.0`
