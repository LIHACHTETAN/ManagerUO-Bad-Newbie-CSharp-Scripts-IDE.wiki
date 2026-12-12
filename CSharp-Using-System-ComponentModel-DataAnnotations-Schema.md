[Українська](CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [Русский](RU-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [English](EN-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [Deutsch](DE-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [Français](FR-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [Italiano](IT-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [Español](ES-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [繁體中文](ZH-TW-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [日本語](JA-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [한국어](KO-CSharp-Using-System-ComponentModel-DataAnnotations-Schema)

# `using System.ComponentModel.DataAnnotations.Schema;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Метадані зіставлення полів моделі й стовпців схеми бази даних.

Основний тип `ColumnAttribute`.

## Коли використовувати

Зазначення назви наявного стовпця під час роботи з ORM, що підтримує такі атрибути.

## Підключення в рушії

- Явна директива `using System.ComponentModel.DataAnnotations.Schema;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.ComponentModel.Annotations.dll`
- Збірка перенаправляє типи до іншої DLL `System.ComponentModel.Annotations.dll`

## Мінімальний приклад · .cs

```csharp
using System.ComponentModel.DataAnnotations.Schema;

System.Console.WriteLine(typeof(ColumnAttribute).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.ComponentModel.DataAnnotations.Schema;

var mapping = new ColumnAttribute("quantity");
Console.WriteLine(mapping.Name);
```

## Дивіться також

- [Microsoft Learn · System.ComponentModel.DataAnnotations.Schema](https://learn.microsoft.com/dotnet/api/system.componentmodel.dataannotations.schema?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.schema?view=net-10.0`
