[Українська](CSharp-Using-Microsoft-CSharp) · [Русский](RU-CSharp-Using-Microsoft-CSharp) · [English](EN-CSharp-Using-Microsoft-CSharp) · [Deutsch](DE-CSharp-Using-Microsoft-CSharp) · [Français](FR-CSharp-Using-Microsoft-CSharp) · [Italiano](IT-CSharp-Using-Microsoft-CSharp) · [Español](ES-CSharp-Using-Microsoft-CSharp) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-CSharp) · [日本語](JA-CSharp-Using-Microsoft-CSharp) · [한국어](KO-CSharp-Using-Microsoft-CSharp)

# `using Microsoft.CSharp;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Provider C# per i generatori CodeDOM esistenti.

Tipo rappresentativo `CSharpCodeProvider`.

## Quando usarlo

Usalo nella pipeline CodeDOM con il pacchetto System.CodeDom. La proprietà FileExtension si legge direttamente.

## Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using Microsoft.CSharp;`
- Assembly `System.CodeDom.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.CodeDom.dll`

## Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using Microsoft.CSharp;

System.Console.WriteLine(typeof(CSharpCodeProvider).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using Microsoft.CSharp;

using var provider = new CSharpCodeProvider();
Console.WriteLine(provider.FileExtension);
```

## Argomenti correlati

- [Microsoft Learn · Microsoft.CSharp](https://learn.microsoft.com/dotnet/api/microsoft.csharp?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.csharp?view=dotnet-plat-ext-10.0`
