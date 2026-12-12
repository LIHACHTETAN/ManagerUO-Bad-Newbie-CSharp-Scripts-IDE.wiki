[Українська](CSharp-Using-System-Runtime-Loader) · [Русский](RU-CSharp-Using-System-Runtime-Loader) · [English](EN-CSharp-Using-System-Runtime-Loader) · [Deutsch](DE-CSharp-Using-System-Runtime-Loader) · [Français](FR-CSharp-Using-System-Runtime-Loader) · [Italiano](IT-CSharp-Using-System-Runtime-Loader) · [Español](ES-CSharp-Using-System-Runtime-Loader) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Loader) · [日本語](JA-CSharp-Using-System-Runtime-Loader) · [한국어](KO-CSharp-Using-System-Runtime-Loader)

# `using System.Runtime.Loader;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Separa i contesti di caricamento degli assembly e le regole di risoluzione.

Tipo rappresentativo `AssemblyLoadContext`.

## Quando usarlo

Usa `AssemblyLoadContext.GetLoadContext` per scoprire quale contesto ha caricato un assembly in un’app con plugin.

## Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.Loader;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`

## Esempio breve · .cs

```csharp
using System.Runtime.Loader;

System.Console.WriteLine(typeof(AssemblyLoadContext).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.Loader;
using System;

var current = AssemblyLoadContext.GetLoadContext(typeof(object).Assembly);
Console.WriteLine(current?.Name);
```

## Argomenti correlati

- [Microsoft Learn · System.Runtime.Loader](https://learn.microsoft.com/dotnet/api/system.runtime.loader?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
