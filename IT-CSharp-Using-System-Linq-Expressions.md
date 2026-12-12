[Українська](CSharp-Using-System-Linq-Expressions) · [Русский](RU-CSharp-Using-System-Linq-Expressions) · [English](EN-CSharp-Using-System-Linq-Expressions) · [Deutsch](DE-CSharp-Using-System-Linq-Expressions) · [Français](FR-CSharp-Using-System-Linq-Expressions) · [Italiano](IT-CSharp-Using-System-Linq-Expressions) · [Español](ES-CSharp-Using-System-Linq-Expressions) · [繁體中文](ZH-TW-CSharp-Using-System-Linq-Expressions) · [日本語](JA-CSharp-Using-System-Linq-Expressions) · [한국어](KO-CSharp-Using-System-Linq-Expressions)

# `using System.Linq.Expressions;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Costruisce alberi di espressioni ispezionabili per query o regole dinamiche.

Tipo rappresentativo `Expression`.

## Quando usarlo

Usa `Expression<Func<…>>` per una condizione che il generatore di query deve ispezionare o che costruisci prima di compilarla in un delegato.

## Disponibilità nel motore

- Direttiva esplicita `using System.Linq.Expressions;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Linq.Expressions.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Linq.Expressions.dll`

## Esempio breve · .cs

```csharp
using System.Linq.Expressions;

System.Console.WriteLine(typeof(Expression).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Linq.Expressions;
using System;

Expression<Func<int, bool>> isHealthy = hp => hp >= 40;
Console.WriteLine(isHealthy.Compile()(55));
```

## Argomenti correlati

- [Microsoft Learn · System.Linq.Expressions](https://learn.microsoft.com/dotnet/api/system.linq.expressions?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
