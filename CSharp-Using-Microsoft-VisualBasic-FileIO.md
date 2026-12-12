[Українська](CSharp-Using-Microsoft-VisualBasic-FileIO) · [Русский](RU-CSharp-Using-Microsoft-VisualBasic-FileIO) · [English](EN-CSharp-Using-Microsoft-VisualBasic-FileIO) · [Deutsch](DE-CSharp-Using-Microsoft-VisualBasic-FileIO) · [Français](FR-CSharp-Using-Microsoft-VisualBasic-FileIO) · [Italiano](IT-CSharp-Using-Microsoft-VisualBasic-FileIO) · [Español](ES-CSharp-Using-Microsoft-VisualBasic-FileIO) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-VisualBasic-FileIO) · [日本語](JA-CSharp-Using-Microsoft-VisualBasic-FileIO) · [한국어](KO-CSharp-Using-Microsoft-VisualBasic-FileIO)

# `using Microsoft.VisualBasic.FileIO;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Парсери тексту й файлові операції з Visual Basic FileSystem.

Основний тип `TextFieldParser`.

## Коли використовувати

Читання таблиці з лапками й комами всередині полів.

## Підключення в рушії

- Явна директива `using Microsoft.VisualBasic.FileIO;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `Microsoft.VisualBasic.Core.dll`
- Збірка перенаправляє типи до іншої DLL `Microsoft.VisualBasic.Core.dll`

## Мінімальний приклад · .cs

```csharp
using Microsoft.VisualBasic.FileIO;

System.Console.WriteLine(typeof(TextFieldParser).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using Microsoft.VisualBasic.FileIO;

using var input = new System.IO.StringReader("\"Iron, pure\",42");
using var parser = new TextFieldParser(input);
parser.SetDelimiters(",");
Console.WriteLine(parser.ReadFields()![0]);
```

## Дивіться також

- [Microsoft Learn · Microsoft.VisualBasic.FileIO](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic.fileio?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic.fileio?view=net-10.0`
