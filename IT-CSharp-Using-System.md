[Українська](CSharp-Using-System) · [Русский](RU-CSharp-Using-System) · [English](EN-CSharp-Using-System) · [Deutsch](DE-CSharp-Using-System) · [Français](FR-CSharp-Using-System) · [Italiano](IT-CSharp-Using-System) · [Español](ES-CSharp-Using-System) · [繁體中文](ZH-TW-CSharp-Using-System) · [日本語](JA-CSharp-Using-System) · [한국어](KO-CSharp-Using-System)

# `using System;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Tipi fondamentali per date, numeri ed errori.

Tipo rappresentativo `DateTimeOffset`.

## Quando usarlo

Registra gli orari con DateTimeOffset per conservare la differenza rispetto a UTC.

## Disponibilità nel motore

- Importato automaticamente in .csx `using System;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.Console.dll`, `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Private.Uri.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.Configuration.ConfigurationManager.dll`, `System.Console.dll`, `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Private.Uri.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`, `System.Threading.Thread.dll`

## Esempio breve · .cs

```csharp
using System;

System.Console.WriteLine(typeof(DateTimeOffset).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;

var ready = new DateTimeOffset(2026, 11, 1, 8, 0, 0, TimeSpan.Zero);
Console.WriteLine(ready.AddMinutes(15).ToString("O"));
```

## Argomenti correlati

- [Microsoft Learn · System](https://learn.microsoft.com/dotnet/api/system?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system?view=net-10.0`
