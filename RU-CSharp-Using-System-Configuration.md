[Українська](CSharp-Using-System-Configuration) · [Русский](RU-CSharp-Using-System-Configuration) · [English](EN-CSharp-Using-System-Configuration) · [Deutsch](DE-CSharp-Using-System-Configuration) · [Français](FR-CSharp-Using-System-Configuration) · [Italiano](IT-CSharp-Using-System-Configuration) · [Español](ES-CSharp-Using-System-Configuration) · [繁體中文](ZH-TW-CSharp-Using-System-Configuration) · [日本語](JA-CSharp-Using-System-Configuration) · [한국어](KO-CSharp-Using-System-Configuration)

# `using System.Configuration;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Типы для работы с разделами XML-конфигурации приложения.

Основной тип `AppSettingsSection`.

## Когда использовать

Сопровождение настроек app.config. При необходимости подключите пакет System.Configuration.ConfigurationManager.

## Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.Configuration;`
- Сборки `System.Configuration.ConfigurationManager.dll`
- Сборка перенаправляет типы в другую DLL `System.Configuration.ConfigurationManager.dll`, `System.Security.Permissions.dll`

## Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.Configuration;

System.Console.WriteLine(typeof(AppSettingsSection).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Configuration;

var section = new AppSettingsSection();
section.Settings.Add("interval", "15");
Console.WriteLine(section.Settings["interval"].Value);
```

## См. также

- [Microsoft Learn · System.Configuration](https://learn.microsoft.com/dotnet/api/system.configuration?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration?view=dotnet-plat-ext-10.0`
