[Українська](CSharp-Using-ClassicUO-Lifetime) · [Русский](RU-CSharp-Using-ClassicUO-Lifetime) · [English](EN-CSharp-Using-ClassicUO-Lifetime) · [Deutsch](DE-CSharp-Using-ClassicUO-Lifetime) · [Français](FR-CSharp-Using-ClassicUO-Lifetime) · [Italiano](IT-CSharp-Using-ClassicUO-Lifetime) · [Español](ES-CSharp-Using-ClassicUO-Lifetime) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Lifetime) · [日本語](JA-CSharp-Using-ClassicUO-Lifetime) · [한국어](KO-CSharp-Using-ClassicUO-Lifetime)

# `using ClassicUO.Lifetime;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Proprietà e ciclo di vita dell’ambiente editor condiviso.

Tipo rappresentativo `SharedRuntimeLifetime`.

## Quando usarlo

Confronta gli identificatori del catalogo dei proprietari dell’editor.

## Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Lifetime;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.CSharp.dll`

## Esempio breve · .cs

```csharp
using ClassicUO.Lifetime;

System.Console.WriteLine(typeof(SharedRuntimeLifetime).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.Lifetime;

Console.WriteLine(SharedRuntimeLifetime.SameCatalogOwner("test", "test"));
```

## Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
