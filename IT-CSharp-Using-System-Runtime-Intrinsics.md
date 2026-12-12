[Українська](CSharp-Using-System-Runtime-Intrinsics) · [Русский](RU-CSharp-Using-System-Runtime-Intrinsics) · [English](EN-CSharp-Using-System-Runtime-Intrinsics) · [Deutsch](DE-CSharp-Using-System-Runtime-Intrinsics) · [Français](FR-CSharp-Using-System-Runtime-Intrinsics) · [Italiano](IT-CSharp-Using-System-Runtime-Intrinsics) · [Español](ES-CSharp-Using-System-Runtime-Intrinsics) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Intrinsics) · [日本語](JA-CSharp-Using-System-Runtime-Intrinsics) · [한국어](KO-CSharp-Using-System-Runtime-Intrinsics)

# `using System.Runtime.Intrinsics;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Crea valori vettoriali di larghezza fissa per operazioni parallele sui dati.

Tipo rappresentativo `Vector128`.

## Quando usarlo

Usa `Vector128` se le misurazioni mostrano che un ciclo critico trae vantaggio dall’elaborazione simultanea di elementi della stessa larghezza.

## Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.Intrinsics;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`

## Esempio breve · .cs

```csharp
using System.Runtime.Intrinsics;

System.Console.WriteLine(typeof(Vector128).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.Intrinsics;
using System;

var vector = Vector128.Create(4);
Console.WriteLine(vector.GetElement(0));
```

## Argomenti correlati

- [Microsoft Learn · System.Runtime.Intrinsics](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
