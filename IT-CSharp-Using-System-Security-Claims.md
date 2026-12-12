[Українська](CSharp-Using-System-Security-Claims) · [Русский](RU-CSharp-Using-System-Security-Claims) · [English](EN-CSharp-Using-System-Security-Claims) · [Deutsch](DE-CSharp-Using-System-Security-Claims) · [Français](FR-CSharp-Using-System-Security-Claims) · [Italiano](IT-CSharp-Using-System-Security-Claims) · [Español](ES-CSharp-Using-System-Security-Claims) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Claims) · [日本語](JA-CSharp-Using-System-Security-Claims) · [한국어](KO-CSharp-Using-System-Security-Claims)

# `using System.Security.Claims;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Rappresenta attestazioni, identità e principal di sicurezza per le decisioni di autorizzazione.

Tipo rappresentativo `Claim`.

## Quando usarlo

Dopo l’autenticazione, usa `Claim` e `ClaimsIdentity` per trasportare un nome verificato o un altro attributo utente.

## Disponibilità nel motore

- Direttiva esplicita `using System.Security.Claims;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Security.Claims.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Security.Claims.dll`

## Esempio breve · .cs

```csharp
using System.Security.Claims;

System.Console.WriteLine(typeof(Claim).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Security.Claims;
using System;

var identity = new ClaimsIdentity(new[] { new Claim(ClaimTypes.Name, "Example") }, "Demo");
Console.WriteLine(identity.Name);
```

## Argomenti correlati

- [Microsoft Learn · System.Security.Claims](https://learn.microsoft.com/dotnet/api/system.security.claims?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
