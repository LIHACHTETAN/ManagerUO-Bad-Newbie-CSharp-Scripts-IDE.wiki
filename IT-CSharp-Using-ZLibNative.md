[Українська](CSharp-Using-ZLibNative) · [Русский](RU-CSharp-Using-ZLibNative) · [English](EN-CSharp-Using-ZLibNative) · [Deutsch](DE-CSharp-Using-ZLibNative) · [Français](FR-CSharp-Using-ZLibNative) · [Italiano](IT-CSharp-Using-ZLibNative) · [Español](ES-CSharp-Using-ZLibNative) · [繁體中文](ZH-TW-CSharp-Using-ZLibNative) · [日本語](JA-CSharp-Using-ZLibNative) · [한국어](KO-CSharp-Using-ZLibNative)

# `using ZLibNative;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Incapsula la compressione zlib per il codice d’integrazione nativa del motore.

Tipo rappresentativo `ZLIBStream`.

## Quando usarlo

Controlla l’assembly che definisce `ZLIBStream` per capire quale wrapper di compressione nativo carica il client.

## Disponibilità nel motore

- Direttiva esplicita `using ZLibNative;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.Utility.dll`

## Esempio breve · .cs

```csharp
using ZLibNative;

System.Console.WriteLine(typeof(ZLIBStream).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using ZLibNative;
using System;

Console.WriteLine(typeof(ZLIBStream).Assembly.GetName().Name);
```

## Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
