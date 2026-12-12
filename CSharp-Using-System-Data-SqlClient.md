[Українська](CSharp-Using-System-Data-SqlClient) · [Русский](RU-CSharp-Using-System-Data-SqlClient) · [English](EN-CSharp-Using-System-Data-SqlClient) · [Deutsch](DE-CSharp-Using-System-Data-SqlClient) · [Français](FR-CSharp-Using-System-Data-SqlClient) · [Italiano](IT-CSharp-Using-System-Data-SqlClient) · [Español](ES-CSharp-Using-System-Data-SqlClient) · [繁體中文](ZH-TW-CSharp-Using-System-Data-SqlClient) · [日本語](JA-CSharp-Using-System-Data-SqlClient) · [한국어](KO-CSharp-Using-System-Data-SqlClient)

# `using System.Data.SqlClient;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Колишній провайдер ADO.NET для SQL Server.

Основний тип `SqlConnectionStringBuilder`.

## Коли використовувати

Супровід проєкту на System.Data.SqlClient. Побудовник допомагає перевірити назви параметрів провайдера.

## Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.Data.SqlClient;`
- Збірки `System.Data.SqlClient.dll`
- Збірка перенаправляє типи до іншої DLL `System.Data.SqlClient.dll`, `System.Security.Permissions.dll`

## Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.Data.SqlClient;

System.Console.WriteLine(typeof(SqlConnectionStringBuilder).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Data.SqlClient;

var profile = new SqlConnectionStringBuilder { InitialCatalog = "Inventory", ConnectTimeout = 5 };
Console.WriteLine(profile.ConnectTimeout);
```

## Дивіться також

- [Microsoft Learn · System.Data.SqlClient](https://learn.microsoft.com/dotnet/api/system.data.sqlclient?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sqlclient?view=dotnet-plat-ext-10.0`
