[Українська](CSharp-Using-System-Data) · [Русский](RU-CSharp-Using-System-Data) · [English](EN-CSharp-Using-System-Data) · [Deutsch](DE-CSharp-Using-System-Data) · [Français](FR-CSharp-Using-System-Data) · [Italiano](IT-CSharp-Using-System-Data) · [Español](ES-CSharp-Using-System-Data) · [繁體中文](ZH-TW-CSharp-Using-System-Data) · [日本語](JA-CSharp-Using-System-Data) · [한국어](KO-CSharp-Using-System-Data)

# `using System.Data;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Таблицы и наборы данных в памяти, перечисления для работы с данными.

Основной тип `DataTable`.

## Когда использовать

Сбор табличных результатов перед созданием отчёта или экспортом.

## Подключение в движке

- Явная директива `using System.Data;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Data.Common.dll`
- Сборка перенаправляет типы в другую DLL `System.Data.Common.dll`, `System.Data.SqlClient.dll`

## Короткий пример · .cs

```csharp
using System.Data;

System.Console.WriteLine(typeof(DataTable).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Data;

using var table = new DataTable("Loot");
table.Columns.Add("Quantity", typeof(int));
table.Rows.Add(42);
Console.WriteLine(table.Rows.Count);
```

## См. также

- [Microsoft Learn · System.Data](https://learn.microsoft.com/dotnet/api/system.data?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data?view=net-10.0`
