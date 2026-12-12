[Українська](CSharp-Using-System-Data-Common) · [Русский](RU-CSharp-Using-System-Data-Common) · [English](EN-CSharp-Using-System-Data-Common) · [Deutsch](DE-CSharp-Using-System-Data-Common) · [Français](FR-CSharp-Using-System-Data-Common) · [Italiano](IT-CSharp-Using-System-Data-Common) · [Español](ES-CSharp-Using-System-Data-Common) · [繁體中文](ZH-TW-CSharp-Using-System-Data-Common) · [日本語](JA-CSharp-Using-System-Data-Common) · [한국어](KO-CSharp-Using-System-Data-Common)

# `using System.Data.Common;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Classi di base e utilità ADO.NET indipendenti dal provider.

Tipo rappresentativo `DbConnectionStringBuilder`.

## Quando usarlo

Crea opzioni di connessione con nome tramite un builder. L’esempio gestisce soltanto le impostazioni.

## Disponibilità nel motore

- Direttiva esplicita `using System.Data.Common;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Data.Common.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Data.Common.dll`, `System.Security.Permissions.dll`

## Esempio breve · .cs

```csharp
using System.Data.Common;

System.Console.WriteLine(typeof(DbConnectionStringBuilder).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Data.Common;

var options = new DbConnectionStringBuilder { ["Application Name"] = "Loot report" };
Console.WriteLine(options.ConnectionString);
```

## Argomenti correlati

- [Microsoft Learn · System.Data.Common](https://learn.microsoft.com/dotnet/api/system.data.common?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.common?view=net-10.0`
