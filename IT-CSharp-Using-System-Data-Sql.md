[Українська](CSharp-Using-System-Data-Sql) · [Русский](RU-CSharp-Using-System-Data-Sql) · [English](EN-CSharp-Using-System-Data-Sql) · [Deutsch](DE-CSharp-Using-System-Data-Sql) · [Français](FR-CSharp-Using-System-Data-Sql) · [Italiano](IT-CSharp-Using-System-Data-Sql) · [Español](ES-CSharp-Using-System-Data-Sql) · [繁體中文](ZH-TW-CSharp-Using-System-Data-Sql) · [日本語](JA-CSharp-Using-System-Data-Sql) · [한국어](KO-CSharp-Using-System-Data-Sql)

# `using System.Data.Sql;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Metadati storici delle richieste di notifica dei comandi SQL.

Tipo rappresentativo `SqlNotificationRequest`.

## Quando usarlo

Controlla la richiesta di un’integrazione SQL Server esistente prima di associarla a un comando.

## Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.Data.Sql;`
- Assembly `System.Data.SqlClient.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Data.SqlClient.dll`

## Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.Data.Sql;

System.Console.WriteLine(typeof(SqlNotificationRequest).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Data.Sql;

var request = new SqlNotificationRequest { Timeout = 30 };
Console.WriteLine(request.Timeout);
```

## Argomenti correlati

- [Microsoft Learn · System.Data.Sql](https://learn.microsoft.com/dotnet/api/system.data.sql?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sql?view=dotnet-plat-ext-10.0`
