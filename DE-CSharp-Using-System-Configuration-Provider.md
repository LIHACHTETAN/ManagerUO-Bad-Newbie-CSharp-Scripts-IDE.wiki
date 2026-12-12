[Українська](CSharp-Using-System-Configuration-Provider) · [Русский](RU-CSharp-Using-System-Configuration-Provider) · [English](EN-CSharp-Using-System-Configuration-Provider) · [Deutsch](DE-CSharp-Using-System-Configuration-Provider) · [Français](FR-CSharp-Using-System-Configuration-Provider) · [Italiano](IT-CSharp-Using-System-Configuration-Provider) · [Español](ES-CSharp-Using-System-Configuration-Provider) · [繁體中文](ZH-TW-CSharp-Using-System-Configuration-Provider) · [日本語](JA-CSharp-Using-System-Configuration-Provider) · [한국어](KO-CSharp-Using-System-Configuration-Provider)

# `using System.Configuration.Provider;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Ältere Erweiterungstypen für Registrierungen von Konfigurationsprovidern.

Beispieltyp `ProviderCollection`.

## Wann verwenden

Erstelle in einer bestehenden .NET-Anwendung eine Registrierung benannter Konfigurationsprovider.

## Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.Configuration.Provider;`
- Assemblys `System.Configuration.ConfigurationManager.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Configuration.ConfigurationManager.dll`

## Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.Configuration.Provider;

System.Console.WriteLine(typeof(ProviderCollection).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Configuration.Provider;

var entries = new ProviderCollection();
Console.WriteLine(entries.Count);
```

## Verwandte Themen

- [Microsoft Learn · System.Configuration.Provider](https://learn.microsoft.com/dotnet/api/system.configuration.provider?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.provider?view=dotnet-plat-ext-10.0`
