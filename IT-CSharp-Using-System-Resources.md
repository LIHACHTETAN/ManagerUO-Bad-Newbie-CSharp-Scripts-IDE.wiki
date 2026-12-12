[Українська](CSharp-Using-System-Resources) · [Русский](RU-CSharp-Using-System-Resources) · [English](EN-CSharp-Using-System-Resources) · [Deutsch](DE-CSharp-Using-System-Resources) · [Français](FR-CSharp-Using-System-Resources) · [Italiano](IT-CSharp-Using-System-Resources) · [Español](ES-CSharp-Using-System-Resources) · [繁體中文](ZH-TW-CSharp-Using-System-Resources) · [日本語](JA-CSharp-Using-System-Resources) · [한국어](KO-CSharp-Using-System-Resources)

# `using System.Resources;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Legge, scrive e seleziona risorse compilate localizzate.

Tipo rappresentativo `ResourceWriter`.

## Quando usarlo

Usa `ResourceWriter` per convertire coppie chiave-valore, come le stringhe dell’interfaccia, in dati binari `.resources`.

## Disponibilità nel motore

- Direttiva esplicita `using System.Resources;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`, `System.Resources.Writer.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`, `System.Resources.Writer.dll`, `System.Runtime.dll`

## Esempio breve · .cs

```csharp
using System.Resources;

System.Console.WriteLine(typeof(ResourceWriter).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Resources;
using System;

using var data = new System.IO.MemoryStream();
using var writer = new ResourceWriter(data);
writer.AddResource("Message", "Ready");
writer.Generate();
Console.WriteLine(data.Length > 0);
```

## Argomenti correlati

- [Microsoft Learn · System.Resources](https://learn.microsoft.com/dotnet/api/system.resources?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
