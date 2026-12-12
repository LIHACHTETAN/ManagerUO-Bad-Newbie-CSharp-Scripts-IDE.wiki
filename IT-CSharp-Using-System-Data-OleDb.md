[Українська](CSharp-Using-System-Data-OleDb) · [Русский](RU-CSharp-Using-System-Data-OleDb) · [English](EN-CSharp-Using-System-Data-OleDb) · [Deutsch](DE-CSharp-Using-System-Data-OleDb) · [Français](FR-CSharp-Using-System-Data-OleDb) · [Italiano](IT-CSharp-Using-System-Data-OleDb) · [Español](ES-CSharp-Using-System-Data-OleDb) · [繁體中文](ZH-TW-CSharp-Using-System-Data-OleDb) · [日本語](JA-CSharp-Using-System-Data-OleDb) · [한국어](KO-CSharp-Using-System-Data-OleDb)

# `using System.Data.OleDb;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Tipi ADO.NET per provider Windows OLE DB esistenti.

Tipo rappresentativo `OleDbType`.

## Quando usarlo

Scegli il tipo di colonna OLE DB in uno strumento che legge un database Access locale. Aggiungi il provider.

## Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.Data.OleDb;`
- Assembly `System.Data.OleDb.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Data.OleDb.dll`, `System.Security.Permissions.dll`

## Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.Data.OleDb;

System.Console.WriteLine(typeof(OleDbType).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Data.OleDb;

OleDbType quantity = OleDbType.Integer;
Console.WriteLine(quantity);
```

## Argomenti correlati

- [Microsoft Learn · System.Data.OleDb](https://learn.microsoft.com/dotnet/api/system.data.oledb?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.oledb?view=dotnet-plat-ext-10.0`
