[Українська](CSharp-Using-System-Data-OleDb) · [Русский](RU-CSharp-Using-System-Data-OleDb) · [English](EN-CSharp-Using-System-Data-OleDb) · [Deutsch](DE-CSharp-Using-System-Data-OleDb) · [Français](FR-CSharp-Using-System-Data-OleDb) · [Italiano](IT-CSharp-Using-System-Data-OleDb) · [Español](ES-CSharp-Using-System-Data-OleDb) · [繁體中文](ZH-TW-CSharp-Using-System-Data-OleDb) · [日本語](JA-CSharp-Using-System-Data-OleDb) · [한국어](KO-CSharp-Using-System-Data-OleDb)

# `using System.Data.OleDb;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

ADO.NET-Typen für vorhandene Windows-OLE-DB-Provider.

Beispieltyp `OleDbType`.

## Wann verwenden

Wähle einen OLE-DB-Spaltentyp für ein Werkzeug, das lokale Access-Dateien liest. Referenziere das Providerpaket.

## Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.Data.OleDb;`
- Assemblys `System.Data.OleDb.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Data.OleDb.dll`, `System.Security.Permissions.dll`

## Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.Data.OleDb;

System.Console.WriteLine(typeof(OleDbType).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Data.OleDb;

OleDbType quantity = OleDbType.Integer;
Console.WriteLine(quantity);
```

## Verwandte Themen

- [Microsoft Learn · System.Data.OleDb](https://learn.microsoft.com/dotnet/api/system.data.oledb?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.oledb?view=dotnet-plat-ext-10.0`
