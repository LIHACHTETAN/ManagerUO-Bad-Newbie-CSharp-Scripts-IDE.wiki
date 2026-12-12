[Українська](CSharp-Using-Microsoft-SqlServer-Server) · [Русский](RU-CSharp-Using-Microsoft-SqlServer-Server) · [English](EN-CSharp-Using-Microsoft-SqlServer-Server) · [Deutsch](DE-CSharp-Using-Microsoft-SqlServer-Server) · [Français](FR-CSharp-Using-Microsoft-SqlServer-Server) · [Italiano](IT-CSharp-Using-Microsoft-SqlServer-Server) · [Español](ES-CSharp-Using-Microsoft-SqlServer-Server) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-SqlServer-Server) · [日本語](JA-CSharp-Using-Microsoft-SqlServer-Server) · [한국어](KO-CSharp-Using-Microsoft-SqlServer-Server)

# `using Microsoft.SqlServer.Server;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Ältere Hilfstypen für SQL-Server-Datensätze, Metadaten und benutzerdefinierte Typen.

Beispieltyp `SqlMetaData`.

## Wann verwenden

Beschreibe das Schema eines Tabellenparameters in einem bestehenden System.Data.SqlClient-Projekt. Prüfe das Providerpaket.

## Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using Microsoft.SqlServer.Server;`
- Assemblys `System.Data.SqlClient.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Data.SqlClient.dll`

## Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using Microsoft.SqlServer.Server;

System.Console.WriteLine(typeof(SqlMetaData).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using Microsoft.SqlServer.Server;

var column = new SqlMetaData("Quantity", System.Data.SqlDbType.Int);
Console.WriteLine(column.Name);
```

## Verwandte Themen

- [Microsoft Learn · Microsoft.SqlServer.Server](https://learn.microsoft.com/dotnet/api/microsoft.sqlserver.server?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.sqlserver.server?view=dotnet-plat-ext-10.0`
