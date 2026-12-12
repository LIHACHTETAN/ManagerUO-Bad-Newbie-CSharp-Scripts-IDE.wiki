[Українська](CSharp-Using-System-ComponentModel-Design) · [Русский](RU-CSharp-Using-System-ComponentModel-Design) · [English](EN-CSharp-Using-System-ComponentModel-Design) · [Deutsch](DE-CSharp-Using-System-ComponentModel-Design) · [Français](FR-CSharp-Using-System-ComponentModel-Design) · [Italiano](IT-CSharp-Using-System-ComponentModel-Design) · [Español](ES-CSharp-Using-System-ComponentModel-Design) · [繁體中文](ZH-TW-CSharp-Using-System-ComponentModel-Design) · [日本語](JA-CSharp-Using-System-ComponentModel-Design) · [한국어](KO-CSharp-Using-System-ComponentModel-Design)

# `using System.ComponentModel.Design;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Dienste und Erweiterungspunkte für Komponentendesigner.

Beispieltyp `ServiceContainer`.

## Wann verwenden

Stelle einen Entwurfshelfer über einen Dienstcontainer bereit, den der Editor beim Schließen freigibt.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.ComponentModel.Design;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.ComponentModel.TypeConverter.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.ComponentModel.TypeConverter.dll`

## Kurzes Beispiel · .cs

```csharp
using System.ComponentModel.Design;

System.Console.WriteLine(typeof(ServiceContainer).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.ComponentModel.Design;

using var services = new ServiceContainer();
services.AddService(typeof(System.Globalization.CultureInfo),
    System.Globalization.CultureInfo.InvariantCulture);
Console.WriteLine(services.GetService(typeof(System.Globalization.CultureInfo)) is not null);
```

## Verwandte Themen

- [Microsoft Learn · System.ComponentModel.Design](https://learn.microsoft.com/dotnet/api/system.componentmodel.design?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.design?view=net-10.0`
