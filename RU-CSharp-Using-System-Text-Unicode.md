[Українська](CSharp-Using-System-Text-Unicode) · [Русский](RU-CSharp-Using-System-Text-Unicode) · [English](EN-CSharp-Using-System-Text-Unicode) · [Deutsch](DE-CSharp-Using-System-Text-Unicode) · [Français](FR-CSharp-Using-System-Text-Unicode) · [Italiano](IT-CSharp-Using-System-Text-Unicode) · [Español](ES-CSharp-Using-System-Text-Unicode) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Unicode) · [日本語](JA-CSharp-Using-System-Text-Unicode) · [한국어](KO-CSharp-Using-System-Text-Unicode)

# `using System.Text.Unicode;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Блоки Unicode и операции с текстом в UTF-8.

Основной тип `UnicodeRanges`.

## Когда использовать

Выбирайте `UnicodeRanges`, когда настройкам кодировщика нужно передать разрешённые диапазоны символов, например Basic Latin для формата с ограниченным алфавитом.

## Подключение в движке

- Явная директива `using System.Text.Unicode;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`, `System.Text.Encodings.Web.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`

## Короткий пример · .cs

```csharp
using System.Text.Unicode;

System.Console.WriteLine(typeof(UnicodeRanges).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Text.Unicode;
using System;

Console.WriteLine(UnicodeRanges.BasicLatin.Length);
```

## См. также

- [Microsoft Learn · System.Text.Unicode](https://learn.microsoft.com/dotnet/api/system.text.unicode?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
