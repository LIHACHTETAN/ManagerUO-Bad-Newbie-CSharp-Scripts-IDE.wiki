[Українська](CSharp-Using-System-Configuration) · [Русский](RU-CSharp-Using-System-Configuration) · [English](EN-CSharp-Using-System-Configuration) · [Deutsch](DE-CSharp-Using-System-Configuration) · [Français](FR-CSharp-Using-System-Configuration) · [Italiano](IT-CSharp-Using-System-Configuration) · [Español](ES-CSharp-Using-System-Configuration) · [繁體中文](ZH-TW-CSharp-Using-System-Configuration) · [日本語](JA-CSharp-Using-System-Configuration) · [한국어](KO-CSharp-Using-System-Configuration)

# `using System.Configuration;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Типи для роботи з розділами XML-конфігурації застосунку.

Основний тип `AppSettingsSection`.

## Коли використовувати

Супровід налаштувань app.config. За потреби додайте пакет System.Configuration.ConfigurationManager.

## Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.Configuration;`
- Збірки `System.Configuration.ConfigurationManager.dll`
- Збірка перенаправляє типи до іншої DLL `System.Configuration.ConfigurationManager.dll`, `System.Security.Permissions.dll`

## Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.Configuration;

System.Console.WriteLine(typeof(AppSettingsSection).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Configuration;

var section = new AppSettingsSection();
section.Settings.Add("interval", "15");
Console.WriteLine(section.Settings["interval"].Value);
```

## Дивіться також

- [Microsoft Learn · System.Configuration](https://learn.microsoft.com/dotnet/api/system.configuration?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration?view=dotnet-plat-ext-10.0`
