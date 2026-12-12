[Українська](CSharp-Using-System-Text-RegularExpressions) · [Русский](RU-CSharp-Using-System-Text-RegularExpressions) · [English](EN-CSharp-Using-System-Text-RegularExpressions) · [Deutsch](DE-CSharp-Using-System-Text-RegularExpressions) · [Français](FR-CSharp-Using-System-Text-RegularExpressions) · [Italiano](IT-CSharp-Using-System-Text-RegularExpressions) · [Español](ES-CSharp-Using-System-Text-RegularExpressions) · [繁體中文](ZH-TW-CSharp-Using-System-Text-RegularExpressions) · [日本語](JA-CSharp-Using-System-Text-RegularExpressions) · [한국어](KO-CSharp-Using-System-Text-RegularExpressions)

# `using System.Text.RegularExpressions;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Пошук, перевірка й заміна тексту за шаблонами.

Основний тип `Regex`.

## Коли використовувати

Використовуйте `Regex.Match`, коли в рядку з відомим форматом потрібно знайти фрагмент за шаблоном, наприклад витягнути число з текстового лічильника.

## Підключення в рушії

- Явна директива `using System.Text.RegularExpressions;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Text.RegularExpressions.dll`
- Збірка перенаправляє типи до іншої DLL `System.Text.RegularExpressions.dll`

## Мінімальний приклад · .cs

```csharp
using System.Text.RegularExpressions;

System.Console.WriteLine(typeof(Regex).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Text.RegularExpressions;
using System;

var match = Regex.Match("ore: 42", @"\d+");
Console.WriteLine(match.Value);
```

## Дивіться також

- [Microsoft Learn · System.Text.RegularExpressions](https://learn.microsoft.com/dotnet/api/system.text.regularexpressions?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
