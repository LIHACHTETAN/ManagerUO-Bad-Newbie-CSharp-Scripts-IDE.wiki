[Українська](CSharp-Using-System-Data-Sql) · [Русский](RU-CSharp-Using-System-Data-Sql) · [English](EN-CSharp-Using-System-Data-Sql) · [Deutsch](DE-CSharp-Using-System-Data-Sql) · [Français](FR-CSharp-Using-System-Data-Sql) · [Italiano](IT-CSharp-Using-System-Data-Sql) · [Español](ES-CSharp-Using-System-Data-Sql) · [繁體中文](ZH-TW-CSharp-Using-System-Data-Sql) · [日本語](JA-CSharp-Using-System-Data-Sql) · [한국어](KO-CSharp-Using-System-Data-Sql)

# `using System.Data.Sql;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Метаданные запросов уведомлений традиционного SQL Server API.

Основной тип `SqlNotificationRequest`.

## Когда использовать

Чтение параметров уведомления до его связывания с командой SQL Server.

## Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.Data.Sql;`
- Сборки `System.Data.SqlClient.dll`
- Сборка перенаправляет типы в другую DLL `System.Data.SqlClient.dll`

## Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.Data.Sql;

System.Console.WriteLine(typeof(SqlNotificationRequest).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Data.Sql;

var request = new SqlNotificationRequest { Timeout = 30 };
Console.WriteLine(request.Timeout);
```

## См. также

- [Microsoft Learn · System.Data.Sql](https://learn.microsoft.com/dotnet/api/system.data.sql?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sql?view=dotnet-plat-ext-10.0`
