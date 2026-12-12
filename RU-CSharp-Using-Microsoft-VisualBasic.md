[Українська](CSharp-Using-Microsoft-VisualBasic) · [Русский](RU-CSharp-Using-Microsoft-VisualBasic) · [English](EN-CSharp-Using-Microsoft-VisualBasic) · [Deutsch](DE-CSharp-Using-Microsoft-VisualBasic) · [Français](FR-CSharp-Using-Microsoft-VisualBasic) · [Italiano](IT-CSharp-Using-Microsoft-VisualBasic) · [Español](ES-CSharp-Using-Microsoft-VisualBasic) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-VisualBasic) · [日本語](JA-CSharp-Using-Microsoft-VisualBasic) · [한국어](KO-CSharp-Using-Microsoft-VisualBasic)

# `using Microsoft.VisualBasic;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Функции строк и преобразований, общие с Visual Basic.

Основной тип `Strings`.

## Когда использовать

Перенос подпрограммы Visual Basic, извлекающей последние символы идентификатора.

## Подключение в движке

- Явная директива `using Microsoft.VisualBasic;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `Microsoft.VisualBasic.Core.dll`
- Сборка перенаправляет типы в другую DLL `Microsoft.VisualBasic.Core.dll`, `System.CodeDom.dll`

## Короткий пример · .cs

```csharp
using Microsoft.VisualBasic;

System.Console.WriteLine(typeof(Strings).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using Microsoft.VisualBasic;

Console.WriteLine(Strings.Right("ore-0042", 4));
```

## См. также

- [Microsoft Learn · Microsoft.VisualBasic](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic?view=net-10.0`
