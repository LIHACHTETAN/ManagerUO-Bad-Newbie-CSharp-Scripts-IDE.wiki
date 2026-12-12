[Українська](CSharp-Using-ClassicUO-Manager-Core) · [Русский](RU-CSharp-Using-ClassicUO-Manager-Core) · [English](EN-CSharp-Using-ClassicUO-Manager-Core) · [Deutsch](DE-CSharp-Using-ClassicUO-Manager-Core) · [Français](FR-CSharp-Using-ClassicUO-Manager-Core) · [Italiano](IT-CSharp-Using-ClassicUO-Manager-Core) · [Español](ES-CSharp-Using-ClassicUO-Manager-Core) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Manager-Core) · [日本語](JA-CSharp-Using-ClassicUO-Manager-Core) · [한국어](KO-CSharp-Using-ClassicUO-Manager-Core)

# `using ClassicUO.Manager.Core;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Modelli e servizi per profili, sessioni e diagnostica di Manager.

Tipo rappresentativo `ManagerBuildInfo`.

## Quando usarlo

Leggi la versione pubblicata di Manager in un rapporto di integrazione.

## Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Manager.Core;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.Manager.Core.dll`

## Esempio breve · .cs

```csharp
using ClassicUO.Manager.Core;

System.Console.WriteLine(typeof(ManagerBuildInfo).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.Manager.Core;

Console.WriteLine(ManagerBuildInfo.DisplayVersion);
```

## Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
