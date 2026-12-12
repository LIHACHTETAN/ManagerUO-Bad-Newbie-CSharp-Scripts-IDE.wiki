[Українська](CSharp-Using-System-Data-Common) · [Русский](RU-CSharp-Using-System-Data-Common) · [English](EN-CSharp-Using-System-Data-Common) · [Deutsch](DE-CSharp-Using-System-Data-Common) · [Français](FR-CSharp-Using-System-Data-Common) · [Italiano](IT-CSharp-Using-System-Data-Common) · [Español](ES-CSharp-Using-System-Data-Common) · [繁體中文](ZH-TW-CSharp-Using-System-Data-Common) · [日本語](JA-CSharp-Using-System-Data-Common) · [한국어](KO-CSharp-Using-System-Data-Common)

# `using System.Data.Common;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Базові класи й спільні функції ADO.NET, незалежні від провайдера.

Основний тип `DbConnectionStringBuilder`.

## Коли використовувати

Формування іменованих параметрів підключення через об’єкт побудови.

## Підключення в рушії

- Явна директива `using System.Data.Common;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Data.Common.dll`
- Збірка перенаправляє типи до іншої DLL `System.Data.Common.dll`, `System.Security.Permissions.dll`

## Мінімальний приклад · .cs

```csharp
using System.Data.Common;

System.Console.WriteLine(typeof(DbConnectionStringBuilder).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Data.Common;

var options = new DbConnectionStringBuilder { ["Application Name"] = "Loot report" };
Console.WriteLine(options.ConnectionString);
```

## Дивіться також

- [Microsoft Learn · System.Data.Common](https://learn.microsoft.com/dotnet/api/system.data.common?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.common?view=net-10.0`
