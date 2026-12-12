[Українська](CSharp-Using-System-Dynamic) · [Русский](RU-CSharp-Using-System-Dynamic) · [English](EN-CSharp-Using-System-Dynamic) · [Deutsch](DE-CSharp-Using-System-Dynamic) · [Français](FR-CSharp-Using-System-Dynamic) · [Italiano](IT-CSharp-Using-System-Dynamic) · [Español](ES-CSharp-Using-System-Dynamic) · [繁體中文](ZH-TW-CSharp-Using-System-Dynamic) · [日本語](JA-CSharp-Using-System-Dynamic) · [한국어](KO-CSharp-Using-System-Dynamic)

# `using System.Dynamic;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Абстракції динамічного зв’язування й об’єкти з доповнюваними властивостями.

Основний тип `ExpandoObject`.

## Коли використовувати

Створення тимчасового об’єкта, поля якого адаптер додає під час виконання.

## Підключення в рушії

- Явна директива `using System.Dynamic;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Linq.Expressions.dll`
- Збірка перенаправляє типи до іншої DLL `System.Linq.Expressions.dll`

## Мінімальний приклад · .cs

```csharp
using System.Dynamic;

System.Console.WriteLine(typeof(ExpandoObject).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Dynamic;

dynamic row = new ExpandoObject();
row.Quantity = 42;
Console.WriteLine(row.Quantity);
```

## Дивіться також

- [Microsoft Learn · System.Dynamic](https://learn.microsoft.com/dotnet/api/system.dynamic?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.dynamic?view=net-10.0`
