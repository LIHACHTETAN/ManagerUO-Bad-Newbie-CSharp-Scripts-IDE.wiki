[Українська](CSharp-Using-ClassicUO-IO-Audio) · [Русский](RU-CSharp-Using-ClassicUO-IO-Audio) · [English](EN-CSharp-Using-ClassicUO-IO-Audio) · [Deutsch](DE-CSharp-Using-ClassicUO-IO-Audio) · [Français](FR-CSharp-Using-ClassicUO-IO-Audio) · [Italiano](IT-CSharp-Using-ClassicUO-IO-Audio) · [Español](ES-CSharp-Using-ClassicUO-IO-Audio) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-IO-Audio) · [日本語](JA-CSharp-Using-ClassicUO-IO-Audio) · [한국어](KO-CSharp-Using-ClassicUO-IO-Audio)

# `using ClassicUO.IO.Audio;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Tipi di fonti sonore e musicali del client.

Tipo rappresentativo `UOSound`.

## Quando usarlo

Riconosci UOSound in un indice locale delle risorse.

## Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.IO.Audio;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.IO.dll`

## Esempio breve · .cs

```csharp
using ClassicUO.IO.Audio;

System.Console.WriteLine(typeof(UOSound).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.IO.Audio;

Type assetType = typeof(UOSound);
Console.WriteLine(assetType.IsSubclassOf(typeof(Sound)));
```

## Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
