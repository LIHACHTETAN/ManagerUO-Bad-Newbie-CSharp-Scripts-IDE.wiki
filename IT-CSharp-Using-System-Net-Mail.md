[Українська](CSharp-Using-System-Net-Mail) · [Русский](RU-CSharp-Using-System-Net-Mail) · [English](EN-CSharp-Using-System-Net-Mail) · [Deutsch](DE-CSharp-Using-System-Net-Mail) · [Français](FR-CSharp-Using-System-Net-Mail) · [Italiano](IT-CSharp-Using-System-Net-Mail) · [Español](ES-CSharp-Using-System-Net-Mail) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Mail) · [日本語](JA-CSharp-Using-System-Net-Mail) · [한국어](KO-CSharp-Using-System-Net-Mail)

# `using System.Net.Mail;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Rappresenta indirizzi e-mail, messaggi, allegati e il trasporto SMTP precedente.

Tipo rappresentativo `MailMessage`.

## Quando usarlo

Usa `MailMessage` per preparare destinatari, oggetto e corpo di una notifica e mostrarne l’anteprima prima dell’invio.

## Disponibilità nel motore

- Direttiva esplicita `using System.Net.Mail;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Net.Mail.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Net.Mail.dll`, `System.Security.Permissions.dll`

## Esempio breve · .cs

```csharp
using System.Net.Mail;

System.Console.WriteLine(typeof(MailMessage).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net.Mail;
using System;

using var message = new MailMessage("from@example.invalid", "to@example.invalid", "Test", "Preview");
Console.WriteLine(message.Subject);
```

## Argomenti correlati

- [Microsoft Learn · System.Net.Mail](https://learn.microsoft.com/dotnet/api/system.net.mail?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
