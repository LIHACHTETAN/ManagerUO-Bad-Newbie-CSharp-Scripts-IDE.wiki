[Українська](CSharp-Using-System-ComponentModel-DataAnnotations) · [Русский](RU-CSharp-Using-System-ComponentModel-DataAnnotations) · [English](EN-CSharp-Using-System-ComponentModel-DataAnnotations) · [Deutsch](DE-CSharp-Using-System-ComponentModel-DataAnnotations) · [Français](FR-CSharp-Using-System-ComponentModel-DataAnnotations) · [Italiano](IT-CSharp-Using-System-ComponentModel-DataAnnotations) · [Español](ES-CSharp-Using-System-ComponentModel-DataAnnotations) · [繁體中文](ZH-TW-CSharp-Using-System-ComponentModel-DataAnnotations) · [日本語](JA-CSharp-Using-System-ComponentModel-DataAnnotations) · [한국어](KO-CSharp-Using-System-ComponentModel-DataAnnotations)

# `using System.ComponentModel.DataAnnotations;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Декларативные правила валидации и метаданные отображения.

Основной тип `RangeAttribute`.

## Когда использовать

Проверка числового параметра перед применением настроек.

## Подключение в движке

- Явная директива `using System.ComponentModel.DataAnnotations;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.ComponentModel.Annotations.dll`
- Сборка перенаправляет типы в другую DLL `System.ComponentModel.Annotations.dll`

## Короткий пример · .cs

```csharp
using System.ComponentModel.DataAnnotations;

System.Console.WriteLine(typeof(RangeAttribute).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.ComponentModel.DataAnnotations;

var allowed = new RangeAttribute(1, 60);
Console.WriteLine(allowed.IsValid(30));
```

## См. также

- [Microsoft Learn · System.ComponentModel.DataAnnotations](https://learn.microsoft.com/dotnet/api/system.componentmodel.dataannotations?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations?view=net-10.0`
