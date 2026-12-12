[Українська](CSharp-Using-System-Diagnostics-CodeAnalysis) · [Русский](RU-CSharp-Using-System-Diagnostics-CodeAnalysis) · [English](EN-CSharp-Using-System-Diagnostics-CodeAnalysis) · [Deutsch](DE-CSharp-Using-System-Diagnostics-CodeAnalysis) · [Français](FR-CSharp-Using-System-Diagnostics-CodeAnalysis) · [Italiano](IT-CSharp-Using-System-Diagnostics-CodeAnalysis) · [Español](ES-CSharp-Using-System-Diagnostics-CodeAnalysis) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-CodeAnalysis) · [日本語](JA-CSharp-Using-System-Diagnostics-CodeAnalysis) · [한국어](KO-CSharp-Using-System-Diagnostics-CodeAnalysis)

# `using System.Diagnostics.CodeAnalysis;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Attributi per l’analisi del compilatore, inclusa la nullabilità.

Tipo rappresentativo `NotNullWhenAttribute`.

## Quando usarlo

Applica NotNullWhen all’output di un metodo Try se il successo garantisce un valore.

## Disponibilità nel motore

- Direttiva esplicita `using System.Diagnostics.CodeAnalysis;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Esempio breve · .cs

```csharp
using System.Diagnostics.CodeAnalysis;

System.Console.WriteLine(typeof(NotNullWhenAttribute).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Diagnostics.CodeAnalysis;

if (TryLabel(" Iron ", out var label)) Console.WriteLine(label.Length);

static bool TryLabel(string input, [NotNullWhen(true)] out string? value)
{
    value = string.IsNullOrWhiteSpace(input) ? null : input.Trim();
    return value is not null;
}
```

## Argomenti correlati

- [Microsoft Learn · System.Diagnostics.CodeAnalysis](https://learn.microsoft.com/dotnet/api/system.diagnostics.codeanalysis?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis?view=net-10.0`
