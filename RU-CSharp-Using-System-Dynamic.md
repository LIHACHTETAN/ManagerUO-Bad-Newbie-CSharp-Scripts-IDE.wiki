[Українська](CSharp-Using-System-Dynamic) · [Русский](RU-CSharp-Using-System-Dynamic) · [English](EN-CSharp-Using-System-Dynamic) · [Deutsch](DE-CSharp-Using-System-Dynamic) · [Français](FR-CSharp-Using-System-Dynamic) · [Italiano](IT-CSharp-Using-System-Dynamic) · [Español](ES-CSharp-Using-System-Dynamic) · [繁體中文](ZH-TW-CSharp-Using-System-Dynamic) · [日本語](JA-CSharp-Using-System-Dynamic) · [한국어](KO-CSharp-Using-System-Dynamic)

# `using System.Dynamic;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Абстракции динамического связывания и объекты с дополняемым набором свойств.

Основной тип `ExpandoObject`.

## Когда использовать

Создание временного объекта, поля которого адаптер добавляет во время выполнения.

## Подключение в движке

- Явная директива `using System.Dynamic;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Linq.Expressions.dll`
- Сборка перенаправляет типы в другую DLL `System.Linq.Expressions.dll`

## Короткий пример · .cs

```csharp
using System.Dynamic;

System.Console.WriteLine(typeof(ExpandoObject).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Dynamic;

dynamic row = new ExpandoObject();
row.Quantity = 42;
Console.WriteLine(row.Quantity);
```

## См. также

- [Microsoft Learn · System.Dynamic](https://learn.microsoft.com/dotnet/api/system.dynamic?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.dynamic?view=net-10.0`
