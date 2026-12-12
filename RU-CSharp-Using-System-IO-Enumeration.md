[Українська](CSharp-Using-System-IO-Enumeration) · [Русский](RU-CSharp-Using-System-IO-Enumeration) · [English](EN-CSharp-Using-System-IO-Enumeration) · [Deutsch](DE-CSharp-Using-System-IO-Enumeration) · [Français](FR-CSharp-Using-System-IO-Enumeration) · [Italiano](IT-CSharp-Using-System-IO-Enumeration) · [Español](ES-CSharp-Using-System-IO-Enumeration) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Enumeration) · [日本語](JA-CSharp-Using-System-IO-Enumeration) · [한국어](KO-CSharp-Using-System-IO-Enumeration)

# `using System.IO.Enumeration;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Фильтрация имён и настройка обхода каталогов.

Основной тип `FileSystemName`.

## Когда использовать

Чтобы отобрать имена скриптов с суффиксом `.csx` при обходе каталога, проверяйте имя через `FileSystemName.MatchesSimpleExpression` и задавайте чувствительность к регистру по правилам проекта.

## Подключение в движке

- Явная директива `using System.IO.Enumeration;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Короткий пример · .cs

```csharp
using System.IO.Enumeration;

System.Console.WriteLine(typeof(FileSystemName).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.IO.Enumeration;
using System;

Console.WriteLine(FileSystemName.MatchesSimpleExpression("*.csx", "demo.csx"));
```

## См. также

- [Microsoft Learn · System.IO.Enumeration](https://learn.microsoft.com/dotnet/api/system.io.enumeration?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
