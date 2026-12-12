[Українська](CSharp-Using-ClassicUO) · [Русский](RU-CSharp-Using-ClassicUO) · [English](EN-CSharp-Using-ClassicUO) · [Deutsch](DE-CSharp-Using-ClassicUO) · [Français](FR-CSharp-Using-ClassicUO) · [Italiano](IT-CSharp-Using-ClassicUO) · [Español](ES-CSharp-Using-ClassicUO) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO) · [日本語](JA-CSharp-Using-ClassicUO) · [한국어](KO-CSharp-Using-ClassicUO)

# `using ClassicUO;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Tipi di base che collegano il client grafico al processo host.

Tipo rappresentativo `HostBindings`.

## Quando usarlo

Identifica l’adattatore di una build con HostBindings.

## Disponibilità nel motore

- Direttiva esplicita `using ClassicUO;`
- Client grafico, Sessione in background, Editor offline
- Assembly `cuo.dll`

## Esempio breve · .cs

```csharp
using ClassicUO;

System.Console.WriteLine(typeof(HostBindings).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO;

Console.WriteLine(typeof(HostBindings).Assembly.GetName().Name);
```

## Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
