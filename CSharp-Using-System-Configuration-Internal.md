[Українська](CSharp-Using-System-Configuration-Internal) · [Русский](RU-CSharp-Using-System-Configuration-Internal) · [English](EN-CSharp-Using-System-Configuration-Internal) · [Deutsch](DE-CSharp-Using-System-Configuration-Internal) · [Français](FR-CSharp-Using-System-Configuration-Internal) · [Italiano](IT-CSharp-Using-System-Configuration-Internal) · [Español](ES-CSharp-Using-System-Configuration-Internal) · [繁體中文](ZH-TW-CSharp-Using-System-Configuration-Internal) · [日本語](JA-CSharp-Using-System-Configuration-Internal) · [한국어](KO-CSharp-Using-System-Configuration-Internal)

# `using System.Configuration.Internal;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Контракти хоста конфігурації із System.Configuration.

Основний тип `IConfigErrorInfo`.

## Коли використовувати

Перевірка інтерфейсу відомостей про помилку в колишньому хості конфігурації.

## Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.Configuration.Internal;`
- Збірки `System.Configuration.ConfigurationManager.dll`
- Збірка перенаправляє типи до іншої DLL `System.Configuration.ConfigurationManager.dll`

## Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.Configuration.Internal;

System.Console.WriteLine(typeof(IConfigErrorInfo).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Configuration.Internal;

Console.WriteLine(typeof(IConfigErrorInfo).IsInterface);
```

## Дивіться також

- [Microsoft Learn · System.Configuration.Internal](https://learn.microsoft.com/dotnet/api/system.configuration.internal?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.internal?view=dotnet-plat-ext-10.0`
