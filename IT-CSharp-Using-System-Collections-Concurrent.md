[Українська](CSharp-Using-System-Collections-Concurrent) · [Русский](RU-CSharp-Using-System-Collections-Concurrent) · [English](EN-CSharp-Using-System-Collections-Concurrent) · [Deutsch](DE-CSharp-Using-System-Collections-Concurrent) · [Français](FR-CSharp-Using-System-Collections-Concurrent) · [Italiano](IT-CSharp-Using-System-Collections-Concurrent) · [Español](ES-CSharp-Using-System-Collections-Concurrent) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-Concurrent) · [日本語](JA-CSharp-Using-System-Collections-Concurrent) · [한국어](KO-CSharp-Using-System-Collections-Concurrent)

# `using System.Collections.Concurrent;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Raccolte sicure per operazioni simultanee.

Tipo rappresentativo `ConcurrentQueue<T>`.

## Quando usarlo

Trasmetti messaggi tra attività tramite ConcurrentQueue.

## Disponibilità nel motore

- Direttiva esplicita `using System.Collections.Concurrent;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Collections.Concurrent.dll`, `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Collections.Concurrent.dll`, `System.Private.CoreLib.dll`

## Esempio breve · .cs

```csharp
using System.Collections.Concurrent;

System.Console.WriteLine(typeof(ConcurrentQueue<int>).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Collections.Concurrent;

var queue = new ConcurrentQueue<string>();
queue.Enqueue("Inventory refreshed");
if (queue.TryDequeue(out var message)) Console.WriteLine(message);
```

## Argomenti correlati

- [Microsoft Learn · System.Collections.Concurrent](https://learn.microsoft.com/dotnet/api/system.collections.concurrent?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.concurrent?view=net-10.0`
