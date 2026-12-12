[Українська](CSharp-Using-Microsoft-SqlServer-Server) · [Русский](RU-CSharp-Using-Microsoft-SqlServer-Server) · [English](EN-CSharp-Using-Microsoft-SqlServer-Server) · [Deutsch](DE-CSharp-Using-Microsoft-SqlServer-Server) · [Français](FR-CSharp-Using-Microsoft-SqlServer-Server) · [Italiano](IT-CSharp-Using-Microsoft-SqlServer-Server) · [Español](ES-CSharp-Using-Microsoft-SqlServer-Server) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-SqlServer-Server) · [日本語](JA-CSharp-Using-Microsoft-SqlServer-Server) · [한국어](KO-CSharp-Using-Microsoft-SqlServer-Server)

# `using Microsoft.SqlServer.Server;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Tipi storici per record, metadati e tipi definiti dall’utente di SQL Server.

Tipo rappresentativo `SqlMetaData`.

## Quando usarlo

Descrivi lo schema di un parametro tabellare in un progetto System.Data.SqlClient esistente. Verifica il pacchetto del provider.

## Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using Microsoft.SqlServer.Server;`
- Assembly `System.Data.SqlClient.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Data.SqlClient.dll`

## Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using Microsoft.SqlServer.Server;

System.Console.WriteLine(typeof(SqlMetaData).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using Microsoft.SqlServer.Server;

var column = new SqlMetaData("Quantity", System.Data.SqlDbType.Int);
Console.WriteLine(column.Name);
```

## Argomenti correlati

- [Microsoft Learn · Microsoft.SqlServer.Server](https://learn.microsoft.com/dotnet/api/microsoft.sqlserver.server?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.sqlserver.server?view=dotnet-plat-ext-10.0`
