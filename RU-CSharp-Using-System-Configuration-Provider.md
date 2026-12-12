[Українська](CSharp-Using-System-Configuration-Provider) · [Русский](RU-CSharp-Using-System-Configuration-Provider) · [English](EN-CSharp-Using-System-Configuration-Provider) · [Deutsch](DE-CSharp-Using-System-Configuration-Provider) · [Français](FR-CSharp-Using-System-Configuration-Provider) · [Italiano](IT-CSharp-Using-System-Configuration-Provider) · [Español](ES-CSharp-Using-System-Configuration-Provider) · [繁體中文](ZH-TW-CSharp-Using-System-Configuration-Provider) · [日本語](JA-CSharp-Using-System-Configuration-Provider) · [한국어](KO-CSharp-Using-System-Configuration-Provider)

# `using System.Configuration.Provider;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Типы реестра поставщиков конфигурации традиционных приложений .NET.

Основной тип `ProviderCollection`.

## Когда использовать

Работа с именованным реестром поставщиков при сопровождении существующего приложения.

## Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.Configuration.Provider;`
- Сборки `System.Configuration.ConfigurationManager.dll`
- Сборка перенаправляет типы в другую DLL `System.Configuration.ConfigurationManager.dll`

## Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.Configuration.Provider;

System.Console.WriteLine(typeof(ProviderCollection).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Configuration.Provider;

var entries = new ProviderCollection();
Console.WriteLine(entries.Count);
```

## См. также

- [Microsoft Learn · System.Configuration.Provider](https://learn.microsoft.com/dotnet/api/system.configuration.provider?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.provider?view=dotnet-plat-ext-10.0`
