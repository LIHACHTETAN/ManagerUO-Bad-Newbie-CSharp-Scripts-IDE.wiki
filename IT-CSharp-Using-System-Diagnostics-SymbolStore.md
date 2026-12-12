[Українська](CSharp-Using-System-Diagnostics-SymbolStore) · [Русский](RU-CSharp-Using-System-Diagnostics-SymbolStore) · [English](EN-CSharp-Using-System-Diagnostics-SymbolStore) · [Deutsch](DE-CSharp-Using-System-Diagnostics-SymbolStore) · [Français](FR-CSharp-Using-System-Diagnostics-SymbolStore) · [Italiano](IT-CSharp-Using-System-Diagnostics-SymbolStore) · [Español](ES-CSharp-Using-System-Diagnostics-SymbolStore) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-SymbolStore) · [日本語](JA-CSharp-Using-System-Diagnostics-SymbolStore) · [한국어](KO-CSharp-Using-System-Diagnostics-SymbolStore)

# `using System.Diagnostics.SymbolStore;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Contratti e tipi di token per archivi di simboli di debug.

Tipo rappresentativo `SymbolToken`.

## Quando usarlo

Passa o esamina un token di simbolo in uno strumento precedente di elaborazione dei simboli.

## Disponibilità nel motore

- Direttiva esplicita `using System.Diagnostics.SymbolStore;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Diagnostics.StackTrace.dll`, `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Diagnostics.StackTrace.dll`, `System.Private.CoreLib.dll`

## Esempio breve · .cs

```csharp
using System.Diagnostics.SymbolStore;

System.Console.WriteLine(typeof(SymbolToken).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Diagnostics.SymbolStore;

var token = new SymbolToken(0x06000001);
Console.WriteLine($"0x{token.GetToken():X8}");
```

## Argomenti correlati

- [Microsoft Learn · System.Diagnostics.SymbolStore](https://learn.microsoft.com/dotnet/api/system.diagnostics.symbolstore?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.symbolstore?view=net-10.0`
