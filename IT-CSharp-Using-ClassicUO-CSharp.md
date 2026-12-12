[Українська](CSharp-Using-ClassicUO-CSharp) · [Русский](RU-CSharp-Using-ClassicUO-CSharp) · [English](EN-CSharp-Using-ClassicUO-CSharp) · [Deutsch](DE-CSharp-Using-ClassicUO-CSharp) · [Français](FR-CSharp-Using-ClassicUO-CSharp) · [Italiano](IT-CSharp-Using-ClassicUO-CSharp) · [Español](ES-CSharp-Using-ClassicUO-CSharp) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-CSharp) · [日本語](JA-CSharp-Using-ClassicUO-CSharp) · [한국어](KO-CSharp-Using-ClassicUO-CSharp)

# `using ClassicUO.CSharp;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Contesto dello script, interfaccia UO e tipi di esecuzione.

Tipo rappresentativo `CSharpScriptContext`.

## Quando usarlo

Accedi all’output di uno script di gioco in esecuzione tramite il suo contesto attivo.

## Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.CSharp;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.CSharp.dll`

## Esempio breve · .cs

```csharp
using ClassicUO.CSharp;

System.Console.WriteLine(typeof(CSharpScriptContext).Name);
```

## Esempio pratico · .csx

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.CSharp;

var context = CSharpScriptContext.Current;
context.UO.Print("Started");
```

## Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- [C# Scripts IDE](IT-CSharp-IDE)
