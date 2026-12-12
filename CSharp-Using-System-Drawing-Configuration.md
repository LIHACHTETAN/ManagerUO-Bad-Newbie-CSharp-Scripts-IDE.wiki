[Українська](CSharp-Using-System-Drawing-Configuration) · [Русский](RU-CSharp-Using-System-Drawing-Configuration) · [English](EN-CSharp-Using-System-Drawing-Configuration) · [Deutsch](DE-CSharp-Using-System-Drawing-Configuration) · [Français](FR-CSharp-Using-System-Drawing-Configuration) · [Italiano](IT-CSharp-Using-System-Drawing-Configuration) · [Español](ES-CSharp-Using-System-Drawing-Configuration) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Configuration) · [日本語](JA-CSharp-Using-System-Drawing-Configuration) · [한국어](KO-CSharp-Using-System-Drawing-Configuration)

# `using System.Drawing.Configuration;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Метадані старої конфігурації System.Drawing.

Основний тип `SystemDrawingSection`.

## Коли використовувати

Пошук параметрів графіки під час перенесення застосунку .NET Framework. Перевірте посилання для цільової платформи.

## Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.Drawing.Configuration;`
- Збірки `System.Configuration.ConfigurationManager.dll`
- Збірка перенаправляє типи до іншої DLL `System.Configuration.ConfigurationManager.dll`

## Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.Drawing.Configuration;

System.Console.WriteLine(typeof(SystemDrawingSection).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Drawing.Configuration;

Console.WriteLine(typeof(SystemDrawingSection).FullName);
```

## Дивіться також

- [Microsoft Learn · System.Drawing.Configuration](https://learn.microsoft.com/dotnet/api/system.drawing.configuration?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.configuration?view=dotnet-plat-ext-10.0`
