[Українська](CSharp-Using-System-Collections-Generic) · [Русский](RU-CSharp-Using-System-Collections-Generic) · [English](EN-CSharp-Using-System-Collections-Generic) · [Deutsch](DE-CSharp-Using-System-Collections-Generic) · [Français](FR-CSharp-Using-System-Collections-Generic) · [Italiano](IT-CSharp-Using-System-Collections-Generic) · [Español](ES-CSharp-Using-System-Collections-Generic) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-Generic) · [日本語](JA-CSharp-Using-System-Collections-Generic) · [한국어](KO-CSharp-Using-System-Collections-Generic)

# `using System.Collections.Generic;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Elenchi, dizionari, insiemi e code tipizzati.

Tipo rappresentativo `Dictionary<TKey,TValue>`.

## Quando usarlo

Associa un nome a un ID e gestisci le chiavi mancanti con TryGetValue.

## Disponibilità nel motore

- Importato automaticamente in .csx `using System.Collections.Generic;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Collections.dll`, `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Collections.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Esempio breve · .cs

```csharp
using System.Collections.Generic;

System.Console.WriteLine(typeof(Dictionary<string,int>).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Collections.Generic;

var names = new Dictionary<int, string> { [1] = "Iron" };
if (names.TryGetValue(1, out var name)) Console.WriteLine(name);
```

## Argomenti correlati

- [Microsoft Learn · System.Collections.Generic](https://learn.microsoft.com/dotnet/api/system.collections.generic?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic?view=net-10.0`
