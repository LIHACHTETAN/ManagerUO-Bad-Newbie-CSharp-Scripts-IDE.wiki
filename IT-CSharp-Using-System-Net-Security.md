[Українська](CSharp-Using-System-Net-Security) · [Русский](RU-CSharp-Using-System-Net-Security) · [English](EN-CSharp-Using-System-Net-Security) · [Deutsch](DE-CSharp-Using-System-Net-Security) · [Français](FR-CSharp-Using-System-Net-Security) · [Italiano](IT-CSharp-Using-System-Net-Security) · [Español](ES-CSharp-Using-System-Net-Security) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Security) · [日本語](JA-CSharp-Using-System-Net-Security) · [한국어](KO-CSharp-Using-System-Net-Security)

# `using System.Net.Security;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Configura TLS e l’autenticazione dei flussi protetti.

Tipo rappresentativo `SslClientAuthenticationOptions`.

## Quando usarlo

Se l’applicazione gestisce direttamente il TLS client tramite `SslStream`, imposta il nome DNS previsto del server in `SslClientAuthenticationOptions.TargetHost`.

## Disponibilità nel motore

- Direttiva esplicita `using System.Net.Security;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Net.Primitives.dll`, `System.Net.Security.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Net.Primitives.dll`, `System.Net.Security.dll`

## Esempio breve · .cs

```csharp
using System.Net.Security;

System.Console.WriteLine(typeof(SslClientAuthenticationOptions).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net.Security;
using System;

var options = new SslClientAuthenticationOptions { TargetHost = "example.invalid" };
Console.WriteLine(options.TargetHost);
```

## Argomenti correlati

- [Microsoft Learn · System.Net.Security](https://learn.microsoft.com/dotnet/api/system.net.security?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
