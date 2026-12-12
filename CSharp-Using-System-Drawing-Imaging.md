[Українська](CSharp-Using-System-Drawing-Imaging) · [Русский](RU-CSharp-Using-System-Drawing-Imaging) · [English](EN-CSharp-Using-System-Drawing-Imaging) · [Deutsch](DE-CSharp-Using-System-Drawing-Imaging) · [Français](FR-CSharp-Using-System-Drawing-Imaging) · [Italiano](IT-CSharp-Using-System-Drawing-Imaging) · [Español](ES-CSharp-Using-System-Drawing-Imaging) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Imaging) · [日本語](JA-CSharp-Using-System-Drawing-Imaging) · [한국어](KO-CSharp-Using-System-Drawing-Imaging)

# `using System.Drawing.Imaging;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Формати пікселів, кодеки зображень і типи перетворень.

Основний тип `PixelFormat`.

## Коли використовувати

Вибір формату зображення з окремими каналами прозорості, червоного, зеленого й синього.

## Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.Drawing.Imaging;`
- Збірки `System.Drawing.Common.dll`
- Збірка перенаправляє типи до іншої DLL `System.Drawing.Common.dll`

## Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.Drawing.Imaging;

System.Console.WriteLine(typeof(PixelFormat).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Drawing.Imaging;

PixelFormat format = PixelFormat.Format32bppArgb;
Console.WriteLine(format);
```

## Дивіться також

- [Microsoft Learn · System.Drawing.Imaging](https://learn.microsoft.com/dotnet/api/system.drawing.imaging?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.imaging?view=dotnet-plat-ext-10.0`
