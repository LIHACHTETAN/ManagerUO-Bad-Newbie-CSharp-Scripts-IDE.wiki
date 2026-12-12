[Українська](CSharp-Using-InjectionScript-Debugging) · [Русский](RU-CSharp-Using-InjectionScript-Debugging) · [English](EN-CSharp-Using-InjectionScript-Debugging) · [Deutsch](DE-CSharp-Using-InjectionScript-Debugging) · [Français](FR-CSharp-Using-InjectionScript-Debugging) · [Italiano](IT-CSharp-Using-InjectionScript-Debugging) · [Español](ES-CSharp-Using-InjectionScript-Debugging) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Debugging) · [日本語](JA-CSharp-Using-InjectionScript-Debugging) · [한국어](KO-CSharp-Using-InjectionScript-Debugging)

# `using InjectionScript.Debugging;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Rappresenta le istantanee del debugger, le chiamate osservate e i punti di interruzione.

Tipo rappresentativo `DebugVariableSnapshot`.

## Quando usarlo

Usa `DebugVariableSnapshot` per mostrare nel debugger il valore di una variabile acquisito a un punto di interruzione.

## Disponibilità nel motore

- Direttiva esplicita `using InjectionScript.Debugging;`
- Client grafico, Sessione in background, Editor offline
- Assembly `InjectionScript.dll`

## Esempio breve · .cs

```csharp
using InjectionScript.Debugging;

System.Console.WriteLine(typeof(DebugVariableSnapshot).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using InjectionScript.Debugging;
using System;

Console.WriteLine(typeof(DebugVariableSnapshot).GetProperties().Length);
```

## Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
