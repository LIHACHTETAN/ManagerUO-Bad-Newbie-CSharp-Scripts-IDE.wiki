[Українська](CSharp-Using-System-Text-RegularExpressions) · [Русский](RU-CSharp-Using-System-Text-RegularExpressions) · [English](EN-CSharp-Using-System-Text-RegularExpressions) · [Deutsch](DE-CSharp-Using-System-Text-RegularExpressions) · [Français](FR-CSharp-Using-System-Text-RegularExpressions) · [Italiano](IT-CSharp-Using-System-Text-RegularExpressions) · [Español](ES-CSharp-Using-System-Text-RegularExpressions) · [繁體中文](ZH-TW-CSharp-Using-System-Text-RegularExpressions) · [日本語](JA-CSharp-Using-System-Text-RegularExpressions) · [한국어](KO-CSharp-Using-System-Text-RegularExpressions)

# `using System.Text.RegularExpressions;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Поиск, проверка и замена текста по шаблонам.

Основной тип `Regex`.

## Когда использовать

Используйте `Regex.Match`, когда в строке известного формата нужно найти фрагмент по шаблону, например извлечь число из текстового счётчика.

## Подключение в движке

- Явная директива `using System.Text.RegularExpressions;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Text.RegularExpressions.dll`
- Сборка перенаправляет типы в другую DLL `System.Text.RegularExpressions.dll`

## Короткий пример · .cs

```csharp
using System.Text.RegularExpressions;

System.Console.WriteLine(typeof(Regex).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Text.RegularExpressions;
using System;

var match = Regex.Match("ore: 42", @"\d+");
Console.WriteLine(match.Value);
```

## См. также

- [Microsoft Learn · System.Text.RegularExpressions](https://learn.microsoft.com/dotnet/api/system.text.regularexpressions?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
