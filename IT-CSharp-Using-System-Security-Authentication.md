[Українська](CSharp-Using-System-Security-Authentication) · [Русский](RU-CSharp-Using-System-Security-Authentication) · [English](EN-CSharp-Using-System-Security-Authentication) · [Deutsch](DE-CSharp-Using-System-Security-Authentication) · [Français](FR-CSharp-Using-System-Security-Authentication) · [Italiano](IT-CSharp-Using-System-Security-Authentication) · [Español](ES-CSharp-Using-System-Security-Authentication) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Authentication) · [日本語](JA-CSharp-Using-System-Security-Authentication) · [한국어](KO-CSharp-Using-System-Security-Authentication)

# `using System.Security.Authentication;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Definisce gli errori di autenticazione e gli identificatori di protocollo.

Tipo rappresentativo `SslProtocols`.

## Quando usarlo

Usa `SslProtocols.None` per lasciare che la piattaforma negozi la versione TLS secondo i suoi criteri.

## Disponibilità nel motore

- Direttiva esplicita `using System.Security.Authentication;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Net.Primitives.dll`, `System.Net.Security.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Net.Primitives.dll`, `System.Net.Security.dll`

## Esempio breve · .cs

```csharp
using System.Security.Authentication;

System.Console.WriteLine(typeof(SslProtocols).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Security.Authentication;
using System;

var protocols = SslProtocols.None;
Console.WriteLine(protocols);
```

## Argomenti correlati

- [Microsoft Learn · System.Security.Authentication](https://learn.microsoft.com/dotnet/api/system.security.authentication?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
