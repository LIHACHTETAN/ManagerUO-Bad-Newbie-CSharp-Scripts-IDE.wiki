[Українська](CSharp-Using-System-Collections) · [Русский](RU-CSharp-Using-System-Collections) · [English](EN-CSharp-Using-System-Collections) · [Deutsch](DE-CSharp-Using-System-Collections) · [Français](FR-CSharp-Using-System-Collections) · [Italiano](IT-CSharp-Using-System-Collections) · [Español](ES-CSharp-Using-System-Collections) · [繁體中文](ZH-TW-CSharp-Using-System-Collections) · [日本語](JA-CSharp-Using-System-Collections) · [한국어](KO-CSharp-Using-System-Collections)

# `using System.Collections;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Interfacce e contenitori di raccolte non generiche.

Tipo rappresentativo `ArrayList`.

## Quando usarlo

Adatta un’API precedente che accetta IList e restituisce gli elementi come object.

## Disponibilità nel motore

- Direttiva esplicita `using System.Collections;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Collections.NonGeneric.dll`, `System.Collections.dll`, `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Collections.NonGeneric.dll`, `System.Collections.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Esempio breve · .cs

```csharp
using System.Collections;

System.Console.WriteLine(typeof(ArrayList).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Collections;

IList oldList = new ArrayList { "iron", "copper" };
Console.WriteLine(oldList.Count);
```

## Argomenti correlati

- [Microsoft Learn · System.Collections](https://learn.microsoft.com/dotnet/api/system.collections?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections?view=net-10.0`
