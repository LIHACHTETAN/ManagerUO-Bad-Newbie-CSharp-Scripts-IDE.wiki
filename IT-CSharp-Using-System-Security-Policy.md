[Українська](CSharp-Using-System-Security-Policy) · [Русский](RU-CSharp-Using-System-Security-Policy) · [English](EN-CSharp-Using-System-Security-Policy) · [Deutsch](DE-CSharp-Using-System-Security-Policy) · [Français](FR-CSharp-Using-System-Security-Policy) · [Italiano](IT-CSharp-Using-System-Security-Policy) · [Español](ES-CSharp-Using-System-Security-Policy) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Policy) · [日本語](JA-CSharp-Using-System-Security-Policy) · [한국어](KO-CSharp-Using-System-Security-Policy)

# `using System.Security.Policy;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Contiene gli oggetti di evidenza storici delle policy di attendibilità di .NET Framework.

Tipo rappresentativo `Evidence`.

## Quando usarlo

Esamina `Evidence` se una vecchia policy di accesso al codice decideva in base alla provenienza dell’assembly.

## Disponibilità nel motore

- Direttiva esplicita `using System.Security.Policy;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Security.AccessControl.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Security.AccessControl.dll`, `System.Security.Permissions.dll`

## Esempio breve · .cs

```csharp
using System.Security.Policy;

System.Console.WriteLine(typeof(Evidence).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Security.Policy;
using System;

Console.WriteLine(typeof(Evidence).Name);
```

## Argomenti correlati

- [Microsoft Learn · System.Security.Policy](https://learn.microsoft.com/dotnet/api/system.security.policy?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
