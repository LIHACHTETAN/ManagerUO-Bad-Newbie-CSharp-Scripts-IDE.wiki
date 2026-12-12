[Українська](CSharp-Using-System-Dynamic) · [Русский](RU-CSharp-Using-System-Dynamic) · [English](EN-CSharp-Using-System-Dynamic) · [Deutsch](DE-CSharp-Using-System-Dynamic) · [Français](FR-CSharp-Using-System-Dynamic) · [Italiano](IT-CSharp-Using-System-Dynamic) · [Español](ES-CSharp-Using-System-Dynamic) · [繁體中文](ZH-TW-CSharp-Using-System-Dynamic) · [日本語](JA-CSharp-Using-System-Dynamic) · [한국어](KO-CSharp-Using-System-Dynamic)

# `using System.Dynamic;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Astrazioni di binding dinamico e oggetti estendibili.

Tipo rappresentativo `ExpandoObject`.

## Quando usarlo

Crea un oggetto temporaneo i cui membri vengono aggiunti a runtime da un adattatore di compatibilità.

## Disponibilità nel motore

- Direttiva esplicita `using System.Dynamic;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Linq.Expressions.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Linq.Expressions.dll`

## Esempio breve · .cs

```csharp
using System.Dynamic;

System.Console.WriteLine(typeof(ExpandoObject).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Dynamic;

dynamic row = new ExpandoObject();
row.Quantity = 42;
Console.WriteLine(row.Quantity);
```

## Argomenti correlati

- [Microsoft Learn · System.Dynamic](https://learn.microsoft.com/dotnet/api/system.dynamic?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.dynamic?view=net-10.0`
