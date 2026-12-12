[Українська](CSharp-Using-System-Data-Odbc) · [Русский](RU-CSharp-Using-System-Data-Odbc) · [English](EN-CSharp-Using-System-Data-Odbc) · [Deutsch](DE-CSharp-Using-System-Data-Odbc) · [Français](FR-CSharp-Using-System-Data-Odbc) · [Italiano](IT-CSharp-Using-System-Data-Odbc) · [Español](ES-CSharp-Using-System-Data-Odbc) · [繁體中文](ZH-TW-CSharp-Using-System-Data-Odbc) · [日本語](JA-CSharp-Using-System-Data-Odbc) · [한국어](KO-CSharp-Using-System-Data-Odbc)

# `using System.Data.Odbc;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

ADO.NET-Provider für über ODBC konfigurierte Datenquellen.

Beispieltyp `OdbcParameter`.

## Wann verwenden

Lege einen typisierten Parameter an. Die Zielanwendung benötigt das ODBC-Paket und einen passenden Betriebssystemtreiber.

## Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.Data.Odbc;`
- Assemblys `System.Data.Odbc.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Data.Odbc.dll`, `System.Security.Permissions.dll`

## Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.Data.Odbc;

System.Console.WriteLine(typeof(OdbcParameter).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Data.Odbc;

var quantity = new OdbcParameter("quantity", OdbcType.Int) { Value = 42 };
Console.WriteLine(quantity.OdbcType);
```

## Verwandte Themen

- [Microsoft Learn · System.Data.Odbc](https://learn.microsoft.com/dotnet/api/system.data.odbc?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.odbc?view=dotnet-plat-ext-10.0`
