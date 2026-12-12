[Українська](CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Русский](RU-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [English](EN-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Deutsch](DE-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Français](FR-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Italiano](IT-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Español](ES-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [日本語](JA-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [한국어](KO-CSharp-Using-InjectionScript-Runtime-ObjectTypes)

# `using InjectionScript.Runtime.ObjectTypes;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Descrive i tipi e i membri del catalogo di oggetti nativi del motore.

Tipo rappresentativo `NativeObjectTypeInfo`.

## Quando usarlo

Leggi `NativeObjectTypeInfo` quando il completamento o la documentazione devono mostrare la factory registrata e i membri di un oggetto del motore.

## Disponibilità nel motore

- Direttiva esplicita `using InjectionScript.Runtime.ObjectTypes;`
- Client grafico, Sessione in background, Editor offline
- Assembly `InjectionScript.dll`

## Esempio breve · .cs

```csharp
using InjectionScript.Runtime.ObjectTypes;

System.Console.WriteLine(typeof(NativeObjectTypeInfo).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using InjectionScript.Runtime.ObjectTypes;
using System;

Console.WriteLine(typeof(NativeObjectTypeInfo).GetProperties().Length);
```

## Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
