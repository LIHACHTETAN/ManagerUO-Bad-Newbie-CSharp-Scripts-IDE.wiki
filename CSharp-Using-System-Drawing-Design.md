[Українська](CSharp-Using-System-Drawing-Design) · [Русский](RU-CSharp-Using-System-Drawing-Design) · [English](EN-CSharp-Using-System-Drawing-Design) · [Deutsch](DE-CSharp-Using-System-Drawing-Design) · [Français](FR-CSharp-Using-System-Drawing-Design) · [Italiano](IT-CSharp-Using-System-Drawing-Design) · [Español](ES-CSharp-Using-System-Drawing-Design) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Design) · [日本語](JA-CSharp-Using-System-Drawing-Design) · [한국어](KO-CSharp-Using-System-Drawing-Design)

# `using System.Drawing.Design;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Типи редакторів властивостей і категорій інструментів для дизайнерів графіки.

Основний тип `CategoryNameCollection`.

## Коли використовувати

Перевірка типу категорії під час супроводу компонувальника інтерфейсу Windows.

## Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.Drawing.Design;`
- Збірки `System.Drawing.Common.dll`
- Збірка перенаправляє типи до іншої DLL `System.Drawing.Common.dll`

## Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.Drawing.Design;

System.Console.WriteLine(typeof(CategoryNameCollection).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Drawing.Design;

Console.WriteLine(typeof(CategoryNameCollection).Assembly.GetName().Name);
```

## Дивіться також

- [Microsoft Learn · System.Drawing.Design](https://learn.microsoft.com/dotnet/api/system.drawing.design?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.design?view=dotnet-plat-ext-10.0`
