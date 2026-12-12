[Українська](CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [Русский](RU-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [English](EN-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [Deutsch](DE-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [Français](FR-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [Italiano](IT-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [Español](ES-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [日本語](JA-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [한국어](KO-CSharp-Using-Microsoft-VisualBasic-CompilerServices)

# `using Microsoft.VisualBasic.CompilerServices;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Служебные операции, реализующие семантику компилятора Visual Basic.

Основной тип `Conversions`.

## Когда использовать

Адаптер совместимости, где требуется преобразование точно по правилам Visual Basic.

## Подключение в движке

- Явная директива `using Microsoft.VisualBasic.CompilerServices;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `Microsoft.VisualBasic.Core.dll`
- Сборка перенаправляет типы в другую DLL `Microsoft.VisualBasic.Core.dll`

## Короткий пример · .cs

```csharp
using Microsoft.VisualBasic.CompilerServices;

System.Console.WriteLine(typeof(Conversions).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using Microsoft.VisualBasic.CompilerServices;

int count = Conversions.ToInteger("42");
Console.WriteLine(count + 1);
```

## См. также

- [Microsoft Learn · Microsoft.VisualBasic.CompilerServices](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic.compilerservices?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic.compilerservices?view=net-10.0`
