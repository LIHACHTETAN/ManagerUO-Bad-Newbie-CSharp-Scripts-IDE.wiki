[Українська](CSharp-Using-System-Net-Mail) · [Русский](RU-CSharp-Using-System-Net-Mail) · [English](EN-CSharp-Using-System-Net-Mail) · [Deutsch](DE-CSharp-Using-System-Net-Mail) · [Français](FR-CSharp-Using-System-Net-Mail) · [Italiano](IT-CSharp-Using-System-Net-Mail) · [Español](ES-CSharp-Using-System-Net-Mail) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Mail) · [日本語](JA-CSharp-Using-System-Net-Mail) · [한국어](KO-CSharp-Using-System-Net-Mail)

# `using System.Net.Mail;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Modela direcciones de correo, mensajes, adjuntos y el transporte SMTP heredado.

Tipo representativo `MailMessage`.

## Cuándo usarlo

Prepara destinatarios, asunto y cuerpo de una notificación con `MailMessage` para verla antes de enviarla.

## Disponibilidad en el motor

- Directiva explícita `using System.Net.Mail;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Net.Mail.dll`
- El ensamblado reenvía tipos a otra DLL `System.Net.Mail.dll`, `System.Security.Permissions.dll`

## Ejemplo breve · .cs

```csharp
using System.Net.Mail;

System.Console.WriteLine(typeof(MailMessage).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Net.Mail;
using System;

using var message = new MailMessage("from@example.invalid", "to@example.invalid", "Test", "Preview");
Console.WriteLine(message.Subject);
```

## Temas relacionados

- [Microsoft Learn · System.Net.Mail](https://learn.microsoft.com/dotnet/api/system.net.mail?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
