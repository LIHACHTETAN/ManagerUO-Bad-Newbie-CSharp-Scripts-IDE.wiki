[Українська](CSharp-Using-System-Data) · [Русский](RU-CSharp-Using-System-Data) · [English](EN-CSharp-Using-System-Data) · [Deutsch](DE-CSharp-Using-System-Data) · [Français](FR-CSharp-Using-System-Data) · [Italiano](IT-CSharp-Using-System-Data) · [Español](ES-CSharp-Using-System-Data) · [繁體中文](ZH-TW-CSharp-Using-System-Data) · [日本語](JA-CSharp-Using-System-Data) · [한국어](KO-CSharp-Using-System-Data)

# `using System.Data;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Tabelle relazionali, set di dati in memoria ed enumerazioni correlate.

Tipo rappresentativo `DataTable`.

## Quando usarlo

Raccogli i risultati tabellari durante la preparazione di un rapporto o di un’esportazione.

## Disponibilità nel motore

- Direttiva esplicita `using System.Data;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Data.Common.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Data.Common.dll`, `System.Data.SqlClient.dll`

## Esempio breve · .cs

```csharp
using System.Data;

System.Console.WriteLine(typeof(DataTable).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Data;

using var table = new DataTable("Loot");
table.Columns.Add("Quantity", typeof(int));
table.Rows.Add(42);
Console.WriteLine(table.Rows.Count);
```

## Argomenti correlati

- [Microsoft Learn · System.Data](https://learn.microsoft.com/dotnet/api/system.data?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data?view=net-10.0`
