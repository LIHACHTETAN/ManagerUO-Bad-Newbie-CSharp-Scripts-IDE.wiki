[Українська](CSharp-Using-System-Net-Mail) · [Русский](RU-CSharp-Using-System-Net-Mail) · [English](EN-CSharp-Using-System-Net-Mail) · [Deutsch](DE-CSharp-Using-System-Net-Mail) · [Français](FR-CSharp-Using-System-Net-Mail) · [Italiano](IT-CSharp-Using-System-Net-Mail) · [Español](ES-CSharp-Using-System-Net-Mail) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Mail) · [日本語](JA-CSharp-Using-System-Net-Mail) · [한국어](KO-CSharp-Using-System-Net-Mail)

# `using System.Net.Mail;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Адреса, письма, вложения и классический транспорт SMTP.

Основной тип `MailMessage`.

## Когда использовать

Создайте `MailMessage`, когда нужно подготовить тему, получателей и тело уведомления для просмотра перед фактической отправкой.

## Подключение в движке

- Явная директива `using System.Net.Mail;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Net.Mail.dll`
- Сборка перенаправляет типы в другую DLL `System.Net.Mail.dll`, `System.Security.Permissions.dll`

## Короткий пример · .cs

```csharp
using System.Net.Mail;

System.Console.WriteLine(typeof(MailMessage).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Net.Mail;
using System;

using var message = new MailMessage("from@example.invalid", "to@example.invalid", "Test", "Preview");
Console.WriteLine(message.Subject);
```

## См. также

- [Microsoft Learn · System.Net.Mail](https://learn.microsoft.com/dotnet/api/system.net.mail?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
