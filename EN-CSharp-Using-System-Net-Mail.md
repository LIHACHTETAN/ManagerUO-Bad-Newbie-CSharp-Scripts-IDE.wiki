[Українська](CSharp-Using-System-Net-Mail) · [Русский](RU-CSharp-Using-System-Net-Mail) · [English](EN-CSharp-Using-System-Net-Mail) · [Deutsch](DE-CSharp-Using-System-Net-Mail) · [Français](FR-CSharp-Using-System-Net-Mail) · [Italiano](IT-CSharp-Using-System-Net-Mail) · [Español](ES-CSharp-Using-System-Net-Mail) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Mail) · [日本語](JA-CSharp-Using-System-Net-Mail) · [한국어](KO-CSharp-Using-System-Net-Mail)

# `using System.Net.Mail;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Models email addresses, messages, attachments and legacy SMTP transport.

Representative type `MailMessage`.

## When to use it

Use `MailMessage` to assemble recipients, subject and body for a notification preview before any delivery step.

## Availability in the engine

- Explicit directive `using System.Net.Mail;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Net.Mail.dll`
- Assembly forwards types to another DLL `System.Net.Mail.dll`, `System.Security.Permissions.dll`

## Quick example · .cs

```csharp
using System.Net.Mail;

System.Console.WriteLine(typeof(MailMessage).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Net.Mail;
using System;

using var message = new MailMessage("from@example.invalid", "to@example.invalid", "Test", "Preview");
Console.WriteLine(message.Subject);
```

## Related topics

- [Microsoft Learn · System.Net.Mail](https://learn.microsoft.com/dotnet/api/system.net.mail?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
