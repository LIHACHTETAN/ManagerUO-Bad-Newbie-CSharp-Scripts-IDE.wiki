[Українська](CSharp-Using-System-Data) · [Русский](RU-CSharp-Using-System-Data) · [English](EN-CSharp-Using-System-Data) · [Deutsch](DE-CSharp-Using-System-Data) · [Français](FR-CSharp-Using-System-Data) · [Italiano](IT-CSharp-Using-System-Data) · [Español](ES-CSharp-Using-System-Data) · [繁體中文](ZH-TW-CSharp-Using-System-Data) · [日本語](JA-CSharp-Using-System-Data) · [한국어](KO-CSharp-Using-System-Data)

# `using System.Data;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Таблиці й набори даних у пам’яті, переліки для роботи з даними.

Основний тип `DataTable`.

## Коли використовувати

Збирання табличних результатів перед створенням звіту або експортом.

## Підключення в рушії

- Явна директива `using System.Data;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Data.Common.dll`
- Збірка перенаправляє типи до іншої DLL `System.Data.Common.dll`, `System.Data.SqlClient.dll`

## Мінімальний приклад · .cs

```csharp
using System.Data;

System.Console.WriteLine(typeof(DataTable).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Data;

using var table = new DataTable("Loot");
table.Columns.Add("Quantity", typeof(int));
table.Rows.Add(42);
Console.WriteLine(table.Rows.Count);
```

## Дивіться також

- [Microsoft Learn · System.Data](https://learn.microsoft.com/dotnet/api/system.data?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data?view=net-10.0`
