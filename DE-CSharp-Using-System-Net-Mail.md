[Українська](CSharp-Using-System-Net-Mail) · [Русский](RU-CSharp-Using-System-Net-Mail) · [English](EN-CSharp-Using-System-Net-Mail) · [Deutsch](DE-CSharp-Using-System-Net-Mail) · [Français](FR-CSharp-Using-System-Net-Mail) · [Italiano](IT-CSharp-Using-System-Net-Mail) · [Español](ES-CSharp-Using-System-Net-Mail) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Mail) · [日本語](JA-CSharp-Using-System-Net-Mail) · [한국어](KO-CSharp-Using-System-Net-Mail)

# `using System.Net.Mail;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Modelliert E-Mail-Adressen, Nachrichten, Anlagen und den älteren SMTP-Transport.

Beispieltyp `MailMessage`.

## Wann verwenden

Stellen Sie mit `MailMessage` Empfänger, Betreff und Nachrichtentext für eine Vorschau vor dem Versand zusammen.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Net.Mail;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Net.Mail.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Net.Mail.dll`, `System.Security.Permissions.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Net.Mail;

System.Console.WriteLine(typeof(MailMessage).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net.Mail;
using System;

using var message = new MailMessage("from@example.invalid", "to@example.invalid", "Test", "Preview");
Console.WriteLine(message.Subject);
```

## Verwandte Themen

- [Microsoft Learn · System.Net.Mail](https://learn.microsoft.com/dotnet/api/system.net.mail?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
