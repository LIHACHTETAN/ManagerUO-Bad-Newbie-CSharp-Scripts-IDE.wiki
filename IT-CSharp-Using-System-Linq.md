[Українська](CSharp-Using-System-Linq) · [Русский](RU-CSharp-Using-System-Linq) · [English](EN-CSharp-Using-System-Linq) · [Deutsch](DE-CSharp-Using-System-Linq) · [Français](FR-CSharp-Using-System-Linq) · [Italiano](IT-CSharp-Using-System-Linq) · [Español](ES-CSharp-Using-System-Linq) · [繁體中文](ZH-TW-CSharp-Using-System-Linq) · [日本語](JA-CSharp-Using-System-Linq) · [한국어](KO-CSharp-Using-System-Linq)

# `using System.Linq;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Filtra, trasforma, raggruppa, unisce e aggrega sequenze.

Tipo rappresentativo `Enumerable`.

## Quando usarlo

Per conservare e ordinare i valori oltre una soglia, applica `Where` e poi `Order`, quindi usa `ToArray` se al chiamante serve un risultato materializzato.

## Disponibilità nel motore

- Importato automaticamente in .csx `using System.Linq;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Collections.Immutable.dll`, `System.Linq.AsyncEnumerable.dll`, `System.Linq.Expressions.dll`, `System.Linq.Parallel.dll`, `System.Linq.Queryable.dll`, `System.Linq.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Linq.Expressions.dll`, `System.Linq.Parallel.dll`, `System.Linq.Queryable.dll`, `System.Linq.dll`

## Esempio breve · .cs

```csharp
using System.Linq;

System.Console.WriteLine(typeof(Enumerable).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Linq;
using System;

int[] hits = [22, 80, 41];
int[] healthy = hits.Where(hp => hp >= 40).Order().ToArray();
Console.WriteLine(string.Join(", ", healthy));
```

## Argomenti correlati

- [Microsoft Learn · System.Linq](https://learn.microsoft.com/dotnet/api/system.linq?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
