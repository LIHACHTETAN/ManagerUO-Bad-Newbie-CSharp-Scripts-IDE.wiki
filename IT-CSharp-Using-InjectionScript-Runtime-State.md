[Українська](CSharp-Using-InjectionScript-Runtime-State) · [Русский](RU-CSharp-Using-InjectionScript-Runtime-State) · [English](EN-CSharp-Using-InjectionScript-Runtime-State) · [Deutsch](DE-CSharp-Using-InjectionScript-Runtime-State) · [Français](FR-CSharp-Using-InjectionScript-Runtime-State) · [Italiano](IT-CSharp-Using-InjectionScript-Runtime-State) · [Español](ES-CSharp-Using-InjectionScript-Runtime-State) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Runtime-State) · [日本語](JA-CSharp-Using-InjectionScript-Runtime-State) · [한국어](KO-CSharp-Using-InjectionScript-Runtime-State)

# `using InjectionScript.Runtime.State;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Contiene lo stato di esecuzione degli script, gli elenchi con nome e i set di equipaggiamento salvati.

Tipo rappresentativo `InjectionRuntimeState`.

## Quando usarlo

Esamina `InjectionRuntimeState` nei test del motore sulla durata delle liste con nome o dei set di equipaggiamento salvati.

## Disponibilità nel motore

- Direttiva esplicita `using InjectionScript.Runtime.State;`
- Client grafico, Sessione in background, Editor offline
- Assembly `InjectionScript.dll`

## Esempio breve · .cs

```csharp
using InjectionScript.Runtime.State;

System.Console.WriteLine(typeof(InjectionRuntimeState).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using InjectionScript.Runtime.State;
using System;

Console.WriteLine(typeof(InjectionRuntimeState).GetProperties().Length);
```

## Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
