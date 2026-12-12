[Українська](CSharp-Using-System-Data-SqlTypes) · [Русский](RU-CSharp-Using-System-Data-SqlTypes) · [English](EN-CSharp-Using-System-Data-SqlTypes) · [Deutsch](DE-CSharp-Using-System-Data-SqlTypes) · [Français](FR-CSharp-Using-System-Data-SqlTypes) · [Italiano](IT-CSharp-Using-System-Data-SqlTypes) · [Español](ES-CSharp-Using-System-Data-SqlTypes) · [繁體中文](ZH-TW-CSharp-Using-System-Data-SqlTypes) · [日本語](JA-CSharp-Using-System-Data-SqlTypes) · [한국어](KO-CSharp-Using-System-Data-SqlTypes)

# `using System.Data.SqlTypes;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Tipi scalari compatibili con SQL, come interi e decimali nullable.

Tipo rappresentativo `SqlInt32`.

## Quando usarlo

Distingui SQL NULL da uno zero numerico nell’elaborazione dei risultati.

## Disponibilità nel motore

- Direttiva esplicita `using System.Data.SqlTypes;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Data.Common.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Data.Common.dll`, `System.Data.SqlClient.dll`

## Esempio breve · .cs

```csharp
using System.Data.SqlTypes;

System.Console.WriteLine(typeof(SqlInt32).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Data.SqlTypes;

SqlInt32 quantity = SqlInt32.Null;
Console.WriteLine(quantity.IsNull ? "Missing" : quantity.Value.ToString());
```

## Argomenti correlati

- [Microsoft Learn · System.Data.SqlTypes](https://learn.microsoft.com/dotnet/api/system.data.sqltypes?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sqltypes?view=net-10.0`
