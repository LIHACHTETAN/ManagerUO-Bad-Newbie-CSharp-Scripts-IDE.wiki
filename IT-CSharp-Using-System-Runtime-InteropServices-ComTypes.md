[Українська](CSharp-Using-System-Runtime-InteropServices-ComTypes) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [English](EN-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-ComTypes)

# `using System.Runtime.InteropServices.ComTypes;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Rappresenta interfacce e layout COM per l’interoperabilità con Windows.

Tipo rappresentativo `STATSTG`.

## Quando usarlo

Leggi con `STATSTG.cbSize` la dimensione del flusso restituita da un componente COM Windows tramite `IStream.Stat`.

## Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.InteropServices.ComTypes;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`

## Esempio breve · .cs

```csharp
using System.Runtime.InteropServices.ComTypes;

System.Console.WriteLine(typeof(STATSTG).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.InteropServices.ComTypes;
using System;

var storage = new STATSTG { cbSize = 128 };
Console.WriteLine(storage.cbSize);
```

## Argomenti correlati

- [Microsoft Learn · System.Runtime.InteropServices.ComTypes](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.comtypes?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
