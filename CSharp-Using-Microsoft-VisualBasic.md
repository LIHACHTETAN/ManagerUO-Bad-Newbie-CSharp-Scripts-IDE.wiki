[Українська](CSharp-Using-Microsoft-VisualBasic) · [Русский](RU-CSharp-Using-Microsoft-VisualBasic) · [English](EN-CSharp-Using-Microsoft-VisualBasic) · [Deutsch](DE-CSharp-Using-Microsoft-VisualBasic) · [Français](FR-CSharp-Using-Microsoft-VisualBasic) · [Italiano](IT-CSharp-Using-Microsoft-VisualBasic) · [Español](ES-CSharp-Using-Microsoft-VisualBasic) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-VisualBasic) · [日本語](JA-CSharp-Using-Microsoft-VisualBasic) · [한국어](KO-CSharp-Using-Microsoft-VisualBasic)

# `using Microsoft.VisualBasic;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Функції рядків і перетворень, спільні з Visual Basic.

Основний тип `Strings`.

## Коли використовувати

Перенесення підпрограми Visual Basic, що дістає останні символи ідентифікатора.

## Підключення в рушії

- Явна директива `using Microsoft.VisualBasic;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `Microsoft.VisualBasic.Core.dll`
- Збірка перенаправляє типи до іншої DLL `Microsoft.VisualBasic.Core.dll`, `System.CodeDom.dll`

## Мінімальний приклад · .cs

```csharp
using Microsoft.VisualBasic;

System.Console.WriteLine(typeof(Strings).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using Microsoft.VisualBasic;

Console.WriteLine(Strings.Right("ore-0042", 4));
```

## Дивіться також

- [Microsoft Learn · Microsoft.VisualBasic](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic?view=net-10.0`
