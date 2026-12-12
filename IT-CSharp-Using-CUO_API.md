[Українська](CSharp-Using-CUO_API) · [Русский](RU-CSharp-Using-CUO_API) · [English](EN-CSharp-Using-CUO_API) · [Deutsch](DE-CSharp-Using-CUO_API) · [Français](FR-CSharp-Using-CUO_API) · [Italiano](IT-CSharp-Using-CUO_API) · [Español](ES-CSharp-Using-CUO_API) · [繁體中文](ZH-TW-CSharp-Using-CUO_API) · [日本語](JA-CSharp-Using-CUO_API) · [한국어](KO-CSharp-Using-CUO_API)

# `using CUO_API;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Definisce i callback di basso livello dei plugin e i tipi di interoperabilità dell’adattatore client.

Tipo rappresentativo `OnCastSpell`.

## Quando usarlo

Verifica la firma di `OnCastSpell` quando la callback di lancio di un incantesimo deve corrispondere alla versione del client.

## Disponibilità nel motore

- Direttiva esplicita `using CUO_API;`
- Client grafico, Sessione in background, Editor offline
- Assembly `cuoapi.dll`

## Esempio breve · .cs

```csharp
using CUO_API;

System.Console.WriteLine(typeof(OnCastSpell).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using CUO_API;
using System;

var signature = typeof(OnCastSpell).GetMethod("Invoke");
Console.WriteLine(signature?.GetParameters().Length);
```

## Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
