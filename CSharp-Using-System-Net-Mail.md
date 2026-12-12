[Українська](CSharp-Using-System-Net-Mail) · [Русский](RU-CSharp-Using-System-Net-Mail) · [English](EN-CSharp-Using-System-Net-Mail) · [Deutsch](DE-CSharp-Using-System-Net-Mail) · [Français](FR-CSharp-Using-System-Net-Mail) · [Italiano](IT-CSharp-Using-System-Net-Mail) · [Español](ES-CSharp-Using-System-Net-Mail) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Mail) · [日本語](JA-CSharp-Using-System-Net-Mail) · [한국어](KO-CSharp-Using-System-Net-Mail)

# `using System.Net.Mail;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Адреси, листи, вкладення й класичний транспорт SMTP.

Основний тип `MailMessage`.

## Коли використовувати

Створіть `MailMessage`, коли потрібно підготувати тему, одержувачів і тіло сповіщення для перегляду перед фактичним надсиланням.

## Підключення в рушії

- Явна директива `using System.Net.Mail;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Net.Mail.dll`
- Збірка перенаправляє типи до іншої DLL `System.Net.Mail.dll`, `System.Security.Permissions.dll`

## Мінімальний приклад · .cs

```csharp
using System.Net.Mail;

System.Console.WriteLine(typeof(MailMessage).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Net.Mail;
using System;

using var message = new MailMessage("from@example.invalid", "to@example.invalid", "Test", "Preview");
Console.WriteLine(message.Subject);
```

## Дивіться також

- [Microsoft Learn · System.Net.Mail](https://learn.microsoft.com/dotnet/api/system.net.mail?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
