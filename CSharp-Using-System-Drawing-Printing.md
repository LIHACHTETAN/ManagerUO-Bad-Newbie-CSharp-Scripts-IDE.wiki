[Українська](CSharp-Using-System-Drawing-Printing) · [Русский](RU-CSharp-Using-System-Drawing-Printing) · [English](EN-CSharp-Using-System-Drawing-Printing) · [Deutsch](DE-CSharp-Using-System-Drawing-Printing) · [Français](FR-CSharp-Using-System-Drawing-Printing) · [Italiano](IT-CSharp-Using-System-Drawing-Printing) · [Español](ES-CSharp-Using-System-Drawing-Printing) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Printing) · [日本語](JA-CSharp-Using-System-Drawing-Printing) · [한국어](KO-CSharp-Using-System-Drawing-Printing)

# `using System.Drawing.Printing;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Параметри сторінки, принтера й завдання друку Windows.

Основний тип `Duplex`.

## Коли використовувати

Вибір одностороннього друку чи напрямку перевертання до звернення до принтера.

## Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.Drawing.Printing;`
- Збірки `System.Drawing.Common.dll`
- Збірка перенаправляє типи до іншої DLL `System.Drawing.Common.dll`, `System.Security.Permissions.dll`

## Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.Drawing.Printing;

System.Console.WriteLine(typeof(Duplex).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Drawing.Printing;

Duplex mode = Duplex.Simplex;
Console.WriteLine(mode);
```

## Дивіться також

- [Microsoft Learn · System.Drawing.Printing](https://learn.microsoft.com/dotnet/api/system.drawing.printing?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.printing?view=dotnet-plat-ext-10.0`
