[Українська](CSharp-Using-System-Collections-Frozen) · [Русский](RU-CSharp-Using-System-Collections-Frozen) · [English](EN-CSharp-Using-System-Collections-Frozen) · [Deutsch](DE-CSharp-Using-System-Collections-Frozen) · [Français](FR-CSharp-Using-System-Collections-Frozen) · [Italiano](IT-CSharp-Using-System-Collections-Frozen) · [Español](ES-CSharp-Using-System-Collections-Frozen) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-Frozen) · [日本語](JA-CSharp-Using-System-Collections-Frozen) · [한국어](KO-CSharp-Using-System-Collections-Frozen)

# `using System.Collections.Frozen;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Raccolte in sola lettura ottimizzate per le ricerche dopo la creazione.

Tipo rappresentativo `FrozenDictionary<TKey,TValue>`.

## Quando usarlo

Costruisci una sola volta un catalogo consultato spesso.

## Disponibilità nel motore

- Direttiva esplicita `using System.Collections.Frozen;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Collections.Immutable.dll`

## Esempio breve · .cs

```csharp
using System.Collections.Frozen;

System.Console.WriteLine(typeof(FrozenDictionary<string,int>).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Collections.Frozen;
using System.Collections.Generic;

var items = new Dictionary<int, string> { [42] = "iron" }.ToFrozenDictionary();
Console.WriteLine(items[42]);
```

## Argomenti correlati

- [Microsoft Learn · System.Collections.Frozen](https://learn.microsoft.com/dotnet/api/system.collections.frozen?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.frozen?view=net-10.0`
