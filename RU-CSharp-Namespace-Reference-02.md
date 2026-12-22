# Пространства имён C# 2

<a name="entry-csharp-using-system-data-oledb"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-data-oledb) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb)

<a name="entry-csharp-using-system-data-oledb-using-systemdataoledb"></a>
## `using System.Data.OleDb;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-oledb-назначение"></a>
### Назначение

Типы ADO.NET для существующих провайдеров Windows OLE DB.

Основной тип `OleDbType`.

<a name="entry-csharp-using-system-data-oledb-когда-использовать"></a>
### Когда использовать

Выбор типа столбца при сопровождении программы чтения локальной базы Access. Провайдер подключается отдельно.

<a name="entry-csharp-using-system-data-oledb-подключение-в-движке"></a>
### Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.Data.OleDb;`
- Сборки `System.Data.OleDb.dll`
- Сборка перенаправляет типы в другую DLL `System.Data.OleDb.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-data-oledb-короткий-пример--cs"></a>
### Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.Data.OleDb;

System.Console.WriteLine(typeof(OleDbType).Name);
```

<a name="entry-csharp-using-system-data-oledb-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Data.OleDb;

OleDbType quantity = OleDbType.Integer;
Console.WriteLine(quantity);
```

<a name="entry-csharp-using-system-data-oledb-см-также"></a>
### См. также

- [Microsoft Learn · System.Data.OleDb](https://learn.microsoft.com/dotnet/api/system.data.oledb?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.oledb?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-data-sql"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sql) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sql) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql)

<a name="entry-csharp-using-system-data-sql-using-systemdatasql"></a>
## `using System.Data.Sql;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-sql-назначение"></a>
### Назначение

Метаданные запросов уведомлений традиционного SQL Server API.

Основной тип `SqlNotificationRequest`.

<a name="entry-csharp-using-system-data-sql-когда-использовать"></a>
### Когда использовать

Чтение параметров уведомления до его связывания с командой SQL Server.

<a name="entry-csharp-using-system-data-sql-подключение-в-движке"></a>
### Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.Data.Sql;`
- Сборки `System.Data.SqlClient.dll`
- Сборка перенаправляет типы в другую DLL `System.Data.SqlClient.dll`

<a name="entry-csharp-using-system-data-sql-короткий-пример--cs"></a>
### Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.Data.Sql;

System.Console.WriteLine(typeof(SqlNotificationRequest).Name);
```

<a name="entry-csharp-using-system-data-sql-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Data.Sql;

var request = new SqlNotificationRequest { Timeout = 30 };
Console.WriteLine(request.Timeout);
```

<a name="entry-csharp-using-system-data-sql-см-также"></a>
### См. также

- [Microsoft Learn · System.Data.Sql](https://learn.microsoft.com/dotnet/api/system.data.sql?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sql?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-data-sqlclient"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sqlclient) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sqlclient) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient)

<a name="entry-csharp-using-system-data-sqlclient-using-systemdatasqlclient"></a>
## `using System.Data.SqlClient;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-sqlclient-назначение"></a>
### Назначение

Прежний провайдер ADO.NET для SQL Server.

Основной тип `SqlConnectionStringBuilder`.

<a name="entry-csharp-using-system-data-sqlclient-когда-использовать"></a>
### Когда использовать

Сопровождение проекта на System.Data.SqlClient. Построитель помогает проверить имена параметров провайдера.

<a name="entry-csharp-using-system-data-sqlclient-подключение-в-движке"></a>
### Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.Data.SqlClient;`
- Сборки `System.Data.SqlClient.dll`
- Сборка перенаправляет типы в другую DLL `System.Data.SqlClient.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-data-sqlclient-короткий-пример--cs"></a>
### Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.Data.SqlClient;

System.Console.WriteLine(typeof(SqlConnectionStringBuilder).Name);
```

<a name="entry-csharp-using-system-data-sqlclient-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Data.SqlClient;

var profile = new SqlConnectionStringBuilder { InitialCatalog = "Inventory", ConnectTimeout = 5 };
Console.WriteLine(profile.ConnectTimeout);
```

<a name="entry-csharp-using-system-data-sqlclient-см-также"></a>
### См. также

- [Microsoft Learn · System.Data.SqlClient](https://learn.microsoft.com/dotnet/api/system.data.sqlclient?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sqlclient?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-data-sqltypes"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sqltypes) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sqltypes) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes)

<a name="entry-csharp-using-system-data-sqltypes-using-systemdatasqltypes"></a>
## `using System.Data.SqlTypes;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-sqltypes-назначение"></a>
### Назначение

Простые типы по правилам SQL, включая целые и дробные числа с NULL.

Основной тип `SqlInt32`.

<a name="entry-csharp-using-system-data-sqltypes-когда-использовать"></a>
### Когда использовать

Различение SQL NULL и нуля при обработке значения из базы.

<a name="entry-csharp-using-system-data-sqltypes-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Data.SqlTypes;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Data.Common.dll`
- Сборка перенаправляет типы в другую DLL `System.Data.Common.dll`, `System.Data.SqlClient.dll`

<a name="entry-csharp-using-system-data-sqltypes-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Data.SqlTypes;

System.Console.WriteLine(typeof(SqlInt32).Name);
```

<a name="entry-csharp-using-system-data-sqltypes-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Data.SqlTypes;

SqlInt32 quantity = SqlInt32.Null;
Console.WriteLine(quantity.IsNull ? "Missing" : quantity.Value.ToString());
```

<a name="entry-csharp-using-system-data-sqltypes-см-также"></a>
### См. также

- [Microsoft Learn · System.Data.SqlTypes](https://learn.microsoft.com/dotnet/api/system.data.sqltypes?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sqltypes?view=net-10.0`


<a name="entry-csharp-using-system-data"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-data) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-data) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data)

<a name="entry-csharp-using-system-data-using-systemdata"></a>
## `using System.Data;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-назначение"></a>
### Назначение

Таблицы и наборы данных в памяти, перечисления для работы с данными.

Основной тип `DataTable`.

<a name="entry-csharp-using-system-data-когда-использовать"></a>
### Когда использовать

Сбор табличных результатов перед созданием отчёта или экспортом.

<a name="entry-csharp-using-system-data-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Data;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Data.Common.dll`
- Сборка перенаправляет типы в другую DLL `System.Data.Common.dll`, `System.Data.SqlClient.dll`

<a name="entry-csharp-using-system-data-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Data;

System.Console.WriteLine(typeof(DataTable).Name);
```

<a name="entry-csharp-using-system-data-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Data;

using var table = new DataTable("Loot");
table.Columns.Add("Quantity", typeof(int));
table.Rows.Add(42);
Console.WriteLine(table.Rows.Count);
```

<a name="entry-csharp-using-system-data-см-также"></a>
### См. также

- [Microsoft Learn · System.Data](https://learn.microsoft.com/dotnet/api/system.data?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-codeanalysis"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-codeanalysis) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-codeanalysis) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis)

<a name="entry-csharp-using-system-diagnostics-codeanalysis-using-systemdiagnosticscodeanalysis"></a>
## `using System.Diagnostics.CodeAnalysis;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-codeanalysis-назначение"></a>
### Назначение

Атрибуты подсказок для анализа null и других правил компилятора.

Основной тип `NotNullWhenAttribute`.

<a name="entry-csharp-using-system-diagnostics-codeanalysis-когда-использовать"></a>
### Когда использовать

Описание гарантии выхода метода Try: значение присутствует при результате true.

<a name="entry-csharp-using-system-diagnostics-codeanalysis-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Diagnostics.CodeAnalysis;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-diagnostics-codeanalysis-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Diagnostics.CodeAnalysis;

System.Console.WriteLine(typeof(NotNullWhenAttribute).Name);
```

<a name="entry-csharp-using-system-diagnostics-codeanalysis-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Diagnostics.CodeAnalysis;

if (TryLabel(" Iron ", out var label)) Console.WriteLine(label.Length);

static bool TryLabel(string input, [NotNullWhen(true)] out string? value)
{
    value = string.IsNullOrWhiteSpace(input) ? null : input.Trim();
    return value is not null;
}
```

<a name="entry-csharp-using-system-diagnostics-codeanalysis-см-также"></a>
### См. также

- [Microsoft Learn · System.Diagnostics.CodeAnalysis](https://learn.microsoft.com/dotnet/api/system.diagnostics.codeanalysis?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-contracts"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-contracts) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-contracts) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts)

<a name="entry-csharp-using-system-diagnostics-contracts-using-systemdiagnosticscontracts"></a>
## `using System.Diagnostics.Contracts;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-contracts-назначение"></a>
### Назначение

Атрибуты и категории ошибок прежнего Code Contracts.

Основной тип `ContractFailureKind`.

<a name="entry-csharp-using-system-diagnostics-contracts-когда-использовать"></a>
### Когда использовать

Разбор сообщений старого кода о предусловиях, постусловиях и инвариантах.

<a name="entry-csharp-using-system-diagnostics-contracts-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Diagnostics.Contracts;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Diagnostics.Contracts.dll`, `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-diagnostics-contracts-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Diagnostics.Contracts;

System.Console.WriteLine(typeof(ContractFailureKind).Name);
```

<a name="entry-csharp-using-system-diagnostics-contracts-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Diagnostics.Contracts;

ContractFailureKind failure = ContractFailureKind.Precondition;
Console.WriteLine(failure);
```

<a name="entry-csharp-using-system-diagnostics-contracts-см-также"></a>
### См. также

- [Microsoft Learn · System.Diagnostics.Contracts](https://learn.microsoft.com/dotnet/api/system.diagnostics.contracts?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.contracts?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-eventing-reader"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-eventing-reader) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-eventing-reader) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader)

<a name="entry-csharp-using-system-diagnostics-eventing-reader-using-systemdiagnosticseventingreader"></a>
## `using System.Diagnostics.Eventing.Reader;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-eventing-reader-назначение"></a>
### Назначение

Читатели, запросы и метаданные журналов событий Windows.

Основной тип `PathType`.

<a name="entry-csharp-using-system-diagnostics-eventing-reader-когда-использовать"></a>
### Когда использовать

Выбор между файлом и именованным журналом для диагностического запроса. Для чтения нужны Windows и библиотека EventLog.

<a name="entry-csharp-using-system-diagnostics-eventing-reader-подключение-в-движке"></a>
### Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.Diagnostics.Eventing.Reader;`
- Сборки `System.Diagnostics.EventLog.dll`
- Сборка перенаправляет типы в другую DLL `System.Diagnostics.EventLog.dll`

<a name="entry-csharp-using-system-diagnostics-eventing-reader-короткий-пример--cs"></a>
### Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.Diagnostics.Eventing.Reader;

System.Console.WriteLine(typeof(PathType).Name);
```

<a name="entry-csharp-using-system-diagnostics-eventing-reader-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Diagnostics.Eventing.Reader;

if (OperatingSystem.IsWindows())
{
    PathType location = PathType.FilePath;
    Console.WriteLine(location);
}
```

<a name="entry-csharp-using-system-diagnostics-eventing-reader-см-также"></a>
### См. также

- [Microsoft Learn · System.Diagnostics.Eventing.Reader](https://learn.microsoft.com/dotnet/api/system.diagnostics.eventing.reader?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.eventing.reader?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-diagnostics-metrics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-metrics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-metrics) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics)

<a name="entry-csharp-using-system-diagnostics-metrics-using-systemdiagnosticsmetrics"></a>
## `using System.Diagnostics.Metrics;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-metrics-назначение"></a>
### Назначение

Счётчики, гистограммы и наблюдаемые измерения.

Основной тип `Meter`.

<a name="entry-csharp-using-system-diagnostics-metrics-когда-использовать"></a>
### Когда использовать

Регистрация завершённых операций для уже настроенного слушателя метрик.

<a name="entry-csharp-using-system-diagnostics-metrics-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Diagnostics.Metrics;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Diagnostics.DiagnosticSource.dll`

<a name="entry-csharp-using-system-diagnostics-metrics-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Diagnostics.Metrics;

System.Console.WriteLine(typeof(Meter).Name);
```

<a name="entry-csharp-using-system-diagnostics-metrics-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Diagnostics.Metrics;

using var meter = new Meter("Example.Inventory", "1.0");
var counter = meter.CreateCounter<int>("inventory.checked");
counter.Add(1);
Console.WriteLine(counter.Name);
```

<a name="entry-csharp-using-system-diagnostics-metrics-см-также"></a>
### См. также

- [Microsoft Learn · System.Diagnostics.Metrics](https://learn.microsoft.com/dotnet/api/system.diagnostics.metrics?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.metrics?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-performancedata"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-performancedata) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-performancedata) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-performancedata) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata)

<a name="entry-csharp-using-system-diagnostics-performancedata-using-systemdiagnosticsperformancedata"></a>
## `using System.Diagnostics.PerformanceData;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-performancedata-назначение"></a>
### Назначение

Наборы и типы данных показателей производительности Windows.

Основной тип `CounterSetInstanceType`.

<a name="entry-csharp-using-system-diagnostics-performancedata-когда-использовать"></a>
### Когда использовать

Выбор режима экземпляров счётчиков в диагностическом поставщике Windows. Пример использует только метаданные.

<a name="entry-csharp-using-system-diagnostics-performancedata-подключение-в-движке"></a>
### Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.Diagnostics.PerformanceData;`
- Сборки `System.Diagnostics.PerformanceCounter.dll`
- Сборка перенаправляет типы в другую DLL `System.Diagnostics.PerformanceCounter.dll`

<a name="entry-csharp-using-system-diagnostics-performancedata-короткий-пример--cs"></a>
### Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.Diagnostics.PerformanceData;

System.Console.WriteLine(typeof(CounterSetInstanceType).Name);
```

<a name="entry-csharp-using-system-diagnostics-performancedata-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Diagnostics.PerformanceData;

Console.WriteLine(string.Join(", ", Enum.GetNames<CounterSetInstanceType>()));
```

<a name="entry-csharp-using-system-diagnostics-performancedata-см-также"></a>
### См. также

- [Microsoft Learn · System.Diagnostics.PerformanceData](https://learn.microsoft.com/dotnet/api/system.diagnostics.performancedata?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.performancedata?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-diagnostics-symbolstore"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-symbolstore) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-symbolstore) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-symbolstore) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore)

<a name="entry-csharp-using-system-diagnostics-symbolstore-using-systemdiagnosticssymbolstore"></a>
## `using System.Diagnostics.SymbolStore;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-symbolstore-назначение"></a>
### Назначение

Контракты и токены хранилищ отладочных символов.

Основной тип `SymbolToken`.

<a name="entry-csharp-using-system-diagnostics-symbolstore-когда-использовать"></a>
### Когда использовать

Передача или отображение токена метаданных в инструментах обработки отладочных символов.

<a name="entry-csharp-using-system-diagnostics-symbolstore-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Diagnostics.SymbolStore;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Diagnostics.StackTrace.dll`, `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Diagnostics.StackTrace.dll`, `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-diagnostics-symbolstore-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Diagnostics.SymbolStore;

System.Console.WriteLine(typeof(SymbolToken).Name);
```

<a name="entry-csharp-using-system-diagnostics-symbolstore-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Diagnostics.SymbolStore;

var token = new SymbolToken(0x06000001);
Console.WriteLine($"0x{token.GetToken():X8}");
```

<a name="entry-csharp-using-system-diagnostics-symbolstore-см-также"></a>
### См. также

- [Microsoft Learn · System.Diagnostics.SymbolStore](https://learn.microsoft.com/dotnet/api/system.diagnostics.symbolstore?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.symbolstore?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-tracing"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-tracing) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-tracing) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-tracing) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing)

<a name="entry-csharp-using-system-diagnostics-tracing-using-systemdiagnosticstracing"></a>
## `using System.Diagnostics.Tracing;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-tracing-назначение"></a>
### Назначение

Публикация структурированных событий, слушатели и данные событий.

Основной тип `EventSource`.

<a name="entry-csharp-using-system-diagnostics-tracing-когда-использовать"></a>
### Когда использовать

Отправка именованного события в инструмент диагностики при активном слушателе.

<a name="entry-csharp-using-system-diagnostics-tracing-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Diagnostics.Tracing;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Diagnostics.Tracing.dll`, `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-diagnostics-tracing-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Diagnostics.Tracing;

System.Console.WriteLine(typeof(EventSource).Name);
```

<a name="entry-csharp-using-system-diagnostics-tracing-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Diagnostics.Tracing;

using var trace = new EventSource("Example-Inventory");
if (trace.IsEnabled()) trace.Write("Refresh", new { Count = 42 });
Console.WriteLine(trace.Name);
```

<a name="entry-csharp-using-system-diagnostics-tracing-см-также"></a>
### См. также

- [Microsoft Learn · System.Diagnostics.Tracing](https://learn.microsoft.com/dotnet/api/system.diagnostics.tracing?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.tracing?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics)

<a name="entry-csharp-using-system-diagnostics-using-systemdiagnostics"></a>
## `using System.Diagnostics;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-назначение"></a>
### Назначение

Измерение времени, отладка, трассировка и работа с процессами.

Основной тип `Stopwatch`.

<a name="entry-csharp-using-system-diagnostics-когда-использовать"></a>
### Когда использовать

Измерение длительности операции монотонным секундомером.

<a name="entry-csharp-using-system-diagnostics-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Diagnostics;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Diagnostics.DiagnosticSource.dll`, `System.Diagnostics.FileVersionInfo.dll`, `System.Diagnostics.Process.dll`, `System.Diagnostics.TextWriterTraceListener.dll`, `System.Diagnostics.TraceSource.dll`, `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Diagnostics.EventLog.dll`, `System.Diagnostics.FileVersionInfo.dll`, `System.Diagnostics.PerformanceCounter.dll`, `System.Diagnostics.Process.dll`, `System.Diagnostics.StackTrace.dll`, `System.Diagnostics.TextWriterTraceListener.dll`, `System.Diagnostics.TraceSource.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-diagnostics-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Diagnostics;

System.Console.WriteLine(typeof(Stopwatch).Name);
```

<a name="entry-csharp-using-system-diagnostics-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Diagnostics;

var stopwatch = Stopwatch.StartNew();
int squared = 42 * 42;
stopwatch.Stop();
Console.WriteLine($"{squared}: {stopwatch.Elapsed.TotalMilliseconds:F3} ms");
```

<a name="entry-csharp-using-system-diagnostics-см-также"></a>
### См. также

- [Microsoft Learn · System.Diagnostics](https://learn.microsoft.com/dotnet/api/system.diagnostics?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics?view=net-10.0`


<a name="entry-csharp-using-system-drawing-configuration"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-configuration) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-configuration) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-configuration) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-configuration) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration)

<a name="entry-csharp-using-system-drawing-configuration-using-systemdrawingconfiguration"></a>
## `using System.Drawing.Configuration;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-configuration-назначение"></a>
### Назначение

Метаданные старой конфигурации System.Drawing.

Основной тип `SystemDrawingSection`.

<a name="entry-csharp-using-system-drawing-configuration-когда-использовать"></a>
### Когда использовать

Поиск параметров графики при переносе приложения .NET Framework. Проверьте ссылку для целевой платформы.

<a name="entry-csharp-using-system-drawing-configuration-подключение-в-движке"></a>
### Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.Drawing.Configuration;`
- Сборки `System.Configuration.ConfigurationManager.dll`
- Сборка перенаправляет типы в другую DLL `System.Configuration.ConfigurationManager.dll`

<a name="entry-csharp-using-system-drawing-configuration-короткий-пример--cs"></a>
### Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.Drawing.Configuration;

System.Console.WriteLine(typeof(SystemDrawingSection).Name);
```

<a name="entry-csharp-using-system-drawing-configuration-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Drawing.Configuration;

Console.WriteLine(typeof(SystemDrawingSection).FullName);
```

<a name="entry-csharp-using-system-drawing-configuration-см-также"></a>
### См. также

- [Microsoft Learn · System.Drawing.Configuration](https://learn.microsoft.com/dotnet/api/system.drawing.configuration?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.configuration?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing-design"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-design) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-design) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-design) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-design) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design)

<a name="entry-csharp-using-system-drawing-design-using-systemdrawingdesign"></a>
## `using System.Drawing.Design;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-design-назначение"></a>
### Назначение

Типы редакторов свойств и категорий инструментов для дизайнеров графики.

Основной тип `CategoryNameCollection`.

<a name="entry-csharp-using-system-drawing-design-когда-использовать"></a>
### Когда использовать

Проверка типа категории при сопровождении компоновщика интерфейса Windows.

<a name="entry-csharp-using-system-drawing-design-подключение-в-движке"></a>
### Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.Drawing.Design;`
- Сборки `System.Drawing.Common.dll`
- Сборка перенаправляет типы в другую DLL `System.Drawing.Common.dll`

<a name="entry-csharp-using-system-drawing-design-короткий-пример--cs"></a>
### Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.Drawing.Design;

System.Console.WriteLine(typeof(CategoryNameCollection).Name);
```

<a name="entry-csharp-using-system-drawing-design-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Drawing.Design;

Console.WriteLine(typeof(CategoryNameCollection).Assembly.GetName().Name);
```

<a name="entry-csharp-using-system-drawing-design-см-также"></a>
### См. также

- [Microsoft Learn · System.Drawing.Design](https://learn.microsoft.com/dotnet/api/system.drawing.design?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.design?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing-drawing2d"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-drawing2d) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-drawing2d) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d)

<a name="entry-csharp-using-system-drawing-drawing2d-using-systemdrawingdrawing2d"></a>
## `using System.Drawing.Drawing2D;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-drawing2d-назначение"></a>
### Назначение

Контуры, преобразования и настройки двумерного рендера Windows GDI+.

Основной тип `SmoothingMode`.

<a name="entry-csharp-using-system-drawing-drawing2d-когда-использовать"></a>
### Когда использовать

Выбор сглаживания перед отрисовкой фигур в приложении с System.Drawing.Common.

<a name="entry-csharp-using-system-drawing-drawing2d-подключение-в-движке"></a>
### Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.Drawing.Drawing2D;`
- Сборки `System.Drawing.Common.dll`
- Сборка перенаправляет типы в другую DLL `System.Drawing.Common.dll`

<a name="entry-csharp-using-system-drawing-drawing2d-короткий-пример--cs"></a>
### Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.Drawing.Drawing2D;

System.Console.WriteLine(typeof(SmoothingMode).Name);
```

<a name="entry-csharp-using-system-drawing-drawing2d-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Drawing.Drawing2D;

SmoothingMode smoothing = SmoothingMode.AntiAlias;
Console.WriteLine(smoothing);
```

<a name="entry-csharp-using-system-drawing-drawing2d-см-также"></a>
### См. также

- [Microsoft Learn · System.Drawing.Drawing2D](https://learn.microsoft.com/dotnet/api/system.drawing.drawing2d?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.drawing2d?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing-imaging"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-imaging) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging)

<a name="entry-csharp-using-system-drawing-imaging-using-systemdrawingimaging"></a>
## `using System.Drawing.Imaging;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-imaging-назначение"></a>
### Назначение

Форматы пикселей, кодеки изображений и типы преобразований.

Основной тип `PixelFormat`.

<a name="entry-csharp-using-system-drawing-imaging-когда-использовать"></a>
### Когда использовать

Выбор формата изображения с отдельными каналами прозрачности, красного, зелёного и синего.

<a name="entry-csharp-using-system-drawing-imaging-подключение-в-движке"></a>
### Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.Drawing.Imaging;`
- Сборки `System.Drawing.Common.dll`
- Сборка перенаправляет типы в другую DLL `System.Drawing.Common.dll`

<a name="entry-csharp-using-system-drawing-imaging-короткий-пример--cs"></a>
### Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.Drawing.Imaging;

System.Console.WriteLine(typeof(PixelFormat).Name);
```

<a name="entry-csharp-using-system-drawing-imaging-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Drawing.Imaging;

PixelFormat format = PixelFormat.Format32bppArgb;
Console.WriteLine(format);
```

<a name="entry-csharp-using-system-drawing-imaging-см-также"></a>
### См. также

- [Microsoft Learn · System.Drawing.Imaging](https://learn.microsoft.com/dotnet/api/system.drawing.imaging?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.imaging?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing-printing"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-printing) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing)

<a name="entry-csharp-using-system-drawing-printing-using-systemdrawingprinting"></a>
## `using System.Drawing.Printing;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-printing-назначение"></a>
### Назначение

Параметры страницы, принтера и задания печати Windows.

Основной тип `Duplex`.

<a name="entry-csharp-using-system-drawing-printing-когда-использовать"></a>
### Когда использовать

Выбор односторонней печати или направления переворота до обращения к принтеру.

<a name="entry-csharp-using-system-drawing-printing-подключение-в-движке"></a>
### Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.Drawing.Printing;`
- Сборки `System.Drawing.Common.dll`
- Сборка перенаправляет типы в другую DLL `System.Drawing.Common.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-drawing-printing-короткий-пример--cs"></a>
### Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.Drawing.Printing;

System.Console.WriteLine(typeof(Duplex).Name);
```

<a name="entry-csharp-using-system-drawing-printing-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Drawing.Printing;

Duplex mode = Duplex.Simplex;
Console.WriteLine(mode);
```

<a name="entry-csharp-using-system-drawing-printing-см-также"></a>
### См. также

- [Microsoft Learn · System.Drawing.Printing](https://learn.microsoft.com/dotnet/api/system.drawing.printing?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.printing?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing-text"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-text) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text)

<a name="entry-csharp-using-system-drawing-text-using-systemdrawingtext"></a>
## `using System.Drawing.Text;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-text-назначение"></a>
### Назначение

Настройки отрисовки текста GDI+ и коллекции шрифтов.

Основной тип `TextRenderingHint`.

<a name="entry-csharp-using-system-drawing-text-когда-использовать"></a>
### Когда использовать

Выбор сглаживания подписи в графическом приложении Windows.

<a name="entry-csharp-using-system-drawing-text-подключение-в-движке"></a>
### Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.Drawing.Text;`
- Сборки `System.Drawing.Common.dll`
- Сборка перенаправляет типы в другую DLL `System.Drawing.Common.dll`

<a name="entry-csharp-using-system-drawing-text-короткий-пример--cs"></a>
### Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.Drawing.Text;

System.Console.WriteLine(typeof(TextRenderingHint).Name);
```

<a name="entry-csharp-using-system-drawing-text-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Drawing.Text;

TextRenderingHint style = TextRenderingHint.AntiAliasGridFit;
Console.WriteLine(style);
```

<a name="entry-csharp-using-system-drawing-text-см-также"></a>
### См. также

- [Microsoft Learn · System.Drawing.Text](https://learn.microsoft.com/dotnet/api/system.drawing.text?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.text?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing)

<a name="entry-csharp-using-system-drawing-using-systemdrawing"></a>
## `using System.Drawing;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-назначение"></a>
### Назначение

Двумерная геометрия и цвет. В примере используются переносимые примитивы.

Основной тип `Rectangle`.

<a name="entry-csharp-using-system-drawing-когда-использовать"></a>
### Когда использовать

Проверка попадания точки в прямоугольник интерфейса перед отрисовкой или обработкой ввода.

<a name="entry-csharp-using-system-drawing-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Drawing;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.ComponentModel.TypeConverter.dll`, `System.Drawing.Primitives.dll`
- Сборка перенаправляет типы в другую DLL `System.ComponentModel.TypeConverter.dll`, `System.Drawing.Common.dll`, `System.Drawing.Primitives.dll`

<a name="entry-csharp-using-system-drawing-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Drawing;

System.Console.WriteLine(typeof(Rectangle).Name);
```

<a name="entry-csharp-using-system-drawing-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Drawing;

var journal = new Rectangle(10, 20, 180, 60);
Console.WriteLine(journal.Contains(new Point(30, 35)));
```

<a name="entry-csharp-using-system-drawing-см-также"></a>
### См. также

- [Microsoft Learn · System.Drawing](https://learn.microsoft.com/dotnet/api/system.drawing?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing?view=net-10.0`


<a name="entry-csharp-using-system-dynamic"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic)

<a name="entry-csharp-using-system-dynamic-using-systemdynamic"></a>
## `using System.Dynamic;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-dynamic-назначение"></a>
### Назначение

Абстракции динамического связывания и объекты с дополняемым набором свойств.

Основной тип `ExpandoObject`.

<a name="entry-csharp-using-system-dynamic-когда-использовать"></a>
### Когда использовать

Создание временного объекта, поля которого адаптер добавляет во время выполнения.

<a name="entry-csharp-using-system-dynamic-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Dynamic;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Linq.Expressions.dll`
- Сборка перенаправляет типы в другую DLL `System.Linq.Expressions.dll`

<a name="entry-csharp-using-system-dynamic-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Dynamic;

System.Console.WriteLine(typeof(ExpandoObject).Name);
```

<a name="entry-csharp-using-system-dynamic-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Dynamic;

dynamic row = new ExpandoObject();
row.Quantity = 42;
Console.WriteLine(row.Quantity);
```

<a name="entry-csharp-using-system-dynamic-см-также"></a>
### См. также

- [Microsoft Learn · System.Dynamic](https://learn.microsoft.com/dotnet/api/system.dynamic?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.dynamic?view=net-10.0`


<a name="entry-csharp-using-system-formats-asn1"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1)

<a name="entry-csharp-using-system-formats-asn1-using-systemformatsasn1"></a>
## `using System.Formats.Asn1;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-formats-asn1-назначение"></a>
### Назначение

Двоичное чтение и запись ASN.1 в форматах BER, CER и DER.

Основной тип `AsnReader`.

<a name="entry-csharp-using-system-formats-asn1-когда-использовать"></a>
### Когда использовать

Чтение поля DER целого типа из локального тестового буфера или сертификата.

<a name="entry-csharp-using-system-formats-asn1-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Formats.Asn1;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Formats.Asn1.dll`

<a name="entry-csharp-using-system-formats-asn1-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Formats.Asn1;

System.Console.WriteLine(typeof(AsnReader).Name);
```

<a name="entry-csharp-using-system-formats-asn1-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Formats.Asn1;

var reader = new AsnReader(new byte[] { 0x02, 0x01, 0x2A }, AsnEncodingRules.DER);
Console.WriteLine(reader.ReadInteger());
```

<a name="entry-csharp-using-system-formats-asn1-см-также"></a>
### См. также

- [Microsoft Learn · System.Formats.Asn1](https://learn.microsoft.com/dotnet/api/system.formats.asn1?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.formats.asn1?view=net-10.0`


<a name="entry-csharp-using-system-formats-tar"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar)

<a name="entry-csharp-using-system-formats-tar-using-systemformatstar"></a>
## `using System.Formats.Tar;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-formats-tar-назначение"></a>
### Назначение

Чтение и запись заголовков и содержимого архивов TAR.

Основной тип `TarWriter`.

<a name="entry-csharp-using-system-formats-tar-когда-использовать"></a>
### Когда использовать

Создание небольшого архива в памяти перед передачей его в хранилище.

<a name="entry-csharp-using-system-formats-tar-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Formats.Tar;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Formats.Tar.dll`

<a name="entry-csharp-using-system-formats-tar-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Formats.Tar;

System.Console.WriteLine(typeof(TarWriter).Name);
```

<a name="entry-csharp-using-system-formats-tar-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Formats.Tar;

using var archive = new System.IO.MemoryStream();
using var data = new System.IO.MemoryStream("42"u8.ToArray());
using (var writer = new TarWriter(archive, leaveOpen: true))
    writer.WriteEntry(new PaxTarEntry(TarEntryType.RegularFile, "count.txt") { DataStream = data });
archive.Position = 0;
using var reader = new TarReader(archive);
Console.WriteLine(reader.GetNextEntry()!.Name);
```

<a name="entry-csharp-using-system-formats-tar-см-также"></a>
### См. также

- [Microsoft Learn · System.Formats.Tar](https://learn.microsoft.com/dotnet/api/system.formats.tar?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.formats.tar?view=net-10.0`


<a name="entry-csharp-using-system-io-compression"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression)

<a name="entry-csharp-using-system-io-compression-using-systemiocompression"></a>
## `using System.IO.Compression;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-compression-назначение"></a>
### Назначение

Сжатие потоков и работа с ZIP.

Основной тип `ZipArchive`.

<a name="entry-csharp-using-system-io-compression-когда-использовать"></a>
### Когда использовать

Когда несколько файлов нужно передать как один ZIP, создайте именованные записи через `ZipArchive.CreateEntry` и закройте архив, чтобы завершить запись.

<a name="entry-csharp-using-system-io-compression-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.IO.Compression;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.IO.Compression.Brotli.dll`, `System.IO.Compression.ZipFile.dll`, `System.IO.Compression.dll`
- Сборка перенаправляет типы в другую DLL `System.IO.Compression.Brotli.dll`, `System.IO.Compression.ZipFile.dll`, `System.IO.Compression.dll`

<a name="entry-csharp-using-system-io-compression-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.IO.Compression;

System.Console.WriteLine(typeof(ZipArchive).Name);
```

<a name="entry-csharp-using-system-io-compression-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.IO.Compression;
using System;

using var memory = new System.IO.MemoryStream();
using var zip = new ZipArchive(memory, ZipArchiveMode.Create);
Console.WriteLine(zip.CreateEntry("notes.txt").Name);
```

<a name="entry-csharp-using-system-io-compression-см-также"></a>
### См. также

- [Microsoft Learn · System.IO.Compression](https://learn.microsoft.com/dotnet/api/system.io.compression?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-enumeration"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration)

<a name="entry-csharp-using-system-io-enumeration-using-systemioenumeration"></a>
## `using System.IO.Enumeration;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-enumeration-назначение"></a>
### Назначение

Фильтрация имён и настройка обхода каталогов.

Основной тип `FileSystemName`.

<a name="entry-csharp-using-system-io-enumeration-когда-использовать"></a>
### Когда использовать

Чтобы отобрать имена скриптов с суффиксом `.csx` при обходе каталога, проверяйте имя через `FileSystemName.MatchesSimpleExpression` и задавайте чувствительность к регистру по правилам проекта.

<a name="entry-csharp-using-system-io-enumeration-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.IO.Enumeration;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-io-enumeration-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.IO.Enumeration;

System.Console.WriteLine(typeof(FileSystemName).Name);
```

<a name="entry-csharp-using-system-io-enumeration-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.IO.Enumeration;
using System;

Console.WriteLine(FileSystemName.MatchesSimpleExpression("*.csx", "demo.csx"));
```

<a name="entry-csharp-using-system-io-enumeration-см-также"></a>
### См. также

- [Microsoft Learn · System.IO.Enumeration](https://learn.microsoft.com/dotnet/api/system.io.enumeration?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-isolatedstorage"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage)

<a name="entry-csharp-using-system-io-isolatedstorage-using-systemioisolatedstorage"></a>
## `using System.IO.IsolatedStorage;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-isolatedstorage-назначение"></a>
### Назначение

Хранилище файлов с областью изоляции приложения.

Основной тип `IsolatedStorageFile`.

<a name="entry-csharp-using-system-io-isolatedstorage-когда-использовать"></a>
### Когда использовать

В коде совместимости настройте `IsolatedStorageScope`, когда требуется отдельное файловое хранилище для каждого пользователя или сборки.

<a name="entry-csharp-using-system-io-isolatedstorage-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.IO.IsolatedStorage;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.IO.IsolatedStorage.dll`
- Сборка перенаправляет типы в другую DLL `System.IO.IsolatedStorage.dll`

<a name="entry-csharp-using-system-io-isolatedstorage-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.IO.IsolatedStorage;

System.Console.WriteLine(typeof(IsolatedStorageFile).Name);
```

<a name="entry-csharp-using-system-io-isolatedstorage-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.IO.IsolatedStorage;
using System;

var scope = IsolatedStorageScope.User | IsolatedStorageScope.Assembly;
Console.WriteLine(scope.HasFlag(IsolatedStorageScope.User));
```

<a name="entry-csharp-using-system-io-isolatedstorage-см-также"></a>
### См. также

- [Microsoft Learn · System.IO.IsolatedStorage](https://learn.microsoft.com/dotnet/api/system.io.isolatedstorage?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-memorymappedfiles"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles)

<a name="entry-csharp-using-system-io-memorymappedfiles-using-systemiomemorymappedfiles"></a>
## `using System.IO.MemoryMappedFiles;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-memorymappedfiles-назначение"></a>
### Назначение

Отображение участков файла в память для доступа по смещению.

Основной тип `MemoryMappedFile`.

<a name="entry-csharp-using-system-io-memorymappedfiles-когда-использовать"></a>
### Когда использовать

Для повторного чтения полей бинарного файла по известным смещениям создайте представление карты памяти и проверяйте границы перед операцией.

<a name="entry-csharp-using-system-io-memorymappedfiles-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.IO.MemoryMappedFiles;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.IO.MemoryMappedFiles.dll`
- Сборка перенаправляет типы в другую DLL `System.IO.MemoryMappedFiles.dll`

<a name="entry-csharp-using-system-io-memorymappedfiles-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.IO.MemoryMappedFiles;

System.Console.WriteLine(typeof(MemoryMappedFile).Name);
```

<a name="entry-csharp-using-system-io-memorymappedfiles-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.IO.MemoryMappedFiles;
using System;

using var map = MemoryMappedFile.CreateNew(null, 64);
using var view = map.CreateViewAccessor();
view.Write(0, 42);
Console.WriteLine(view.ReadInt32(0));
```

<a name="entry-csharp-using-system-io-memorymappedfiles-см-также"></a>
### См. также

- [Microsoft Learn · System.IO.MemoryMappedFiles](https://learn.microsoft.com/dotnet/api/system.io.memorymappedfiles?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-packaging"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging)

<a name="entry-csharp-using-system-io-packaging-using-systemiopackaging"></a>
## `using System.IO.Packaging;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-packaging-назначение"></a>
### Назначение

Контейнеры из частей и связей, например документы Open XML.

Основной тип `Package`.

<a name="entry-csharp-using-system-io-packaging-когда-использовать"></a>
### Когда использовать

Используйте `Package`, когда документ Open XML состоит из отдельных частей и нужно найти или добавить связи между ними.

<a name="entry-csharp-using-system-io-packaging-подключение-в-движке"></a>
### Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.IO.Packaging;`
- Сборки `System.IO.Packaging.dll`
- Сборка перенаправляет типы в другую DLL `System.IO.Packaging.dll`

<a name="entry-csharp-using-system-io-packaging-короткий-пример--cs"></a>
### Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.IO.Packaging;

System.Console.WriteLine(typeof(Package).Name);
```

<a name="entry-csharp-using-system-io-packaging-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.IO.Packaging;
using System;
using System.Linq;

using var contents = new System.IO.MemoryStream();
using var package = Package.Open(contents, System.IO.FileMode.Create);
Console.WriteLine(package.GetParts().Count());
```

<a name="entry-csharp-using-system-io-packaging-см-также"></a>
### См. также

- [Microsoft Learn · System.IO.Packaging](https://learn.microsoft.com/dotnet/api/system.io.packaging?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-pipelines"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines)

<a name="entry-csharp-using-system-io-pipelines-using-systemiopipelines"></a>
## `using System.IO.Pipelines;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-pipelines-назначение"></a>
### Назначение

Буферизированная передача байтов между производителем и потребителем.

Основной тип `Pipe`.

<a name="entry-csharp-using-system-io-pipelines-когда-использовать"></a>
### Когда использовать

Используйте `Pipe`, когда один компонент выдаёт порции байтов, а другой разбирает их постепенно. После чтения отмечайте обработанный участок через `AdvanceTo`.

<a name="entry-csharp-using-system-io-pipelines-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.IO.Pipelines;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.IO.Pipelines.dll`

<a name="entry-csharp-using-system-io-pipelines-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.IO.Pipelines;

System.Console.WriteLine(typeof(Pipe).Name);
```

<a name="entry-csharp-using-system-io-pipelines-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.IO.Pipelines;
using System;

var pipe = new Pipe();
await pipe.Writer.WriteAsync(new byte[] { 1, 2 });
pipe.Writer.Complete();
var result = await pipe.Reader.ReadAsync();
Console.WriteLine(result.Buffer.Length);
pipe.Reader.AdvanceTo(result.Buffer.End);
pipe.Reader.Complete();
```

<a name="entry-csharp-using-system-io-pipelines-см-также"></a>
### См. также

- [Microsoft Learn · System.IO.Pipelines](https://learn.microsoft.com/dotnet/api/system.io.pipelines?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-pipes"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes)

<a name="entry-csharp-using-system-io-pipes-using-systemiopipes"></a>
## `using System.IO.Pipes;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-pipes-назначение"></a>
### Назначение

Именованные и анонимные каналы для связи процессов.

Основной тип `NamedPipeClientStream`.

<a name="entry-csharp-using-system-io-pipes-когда-использовать"></a>
### Когда использовать

Используйте `NamedPipeClientStream`, когда клиентскому процессу нужно подключиться к локальной службе по согласованному имени канала.

<a name="entry-csharp-using-system-io-pipes-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.IO.Pipes;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.IO.Pipes.dll`
- Сборка перенаправляет типы в другую DLL `System.IO.Pipes.AccessControl.dll`, `System.IO.Pipes.dll`

<a name="entry-csharp-using-system-io-pipes-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.IO.Pipes;

System.Console.WriteLine(typeof(NamedPipeClientStream).Name);
```

<a name="entry-csharp-using-system-io-pipes-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.IO.Pipes;
using System;

using var connection = new NamedPipeClientStream(".", "example-pipe");
Console.WriteLine(connection.IsConnected);
```

<a name="entry-csharp-using-system-io-pipes-см-также"></a>
### См. также

- [Microsoft Learn · System.IO.Pipes](https://learn.microsoft.com/dotnet/api/system.io.pipes?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-ports"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports)

<a name="entry-csharp-using-system-io-ports-using-systemioports"></a>
## `using System.IO.Ports;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-ports-назначение"></a>
### Назначение

Настройка доступа к последовательным COM-устройствам.

Основной тип `SerialPort`.

<a name="entry-csharp-using-system-io-ports-когда-использовать"></a>
### Когда использовать

Создайте `SerialPort` для локального последовательного устройства и установите скорость, чётность и другие параметры по его документации перед открытием порта.

<a name="entry-csharp-using-system-io-ports-подключение-в-движке"></a>
### Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.IO.Ports;`
- Сборки `System.IO.Ports.dll`
- Сборка перенаправляет типы в другую DLL `System.IO.Ports.dll`

<a name="entry-csharp-using-system-io-ports-короткий-пример--cs"></a>
### Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.IO.Ports;

System.Console.WriteLine(typeof(SerialPort).Name);
```

<a name="entry-csharp-using-system-io-ports-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.IO.Ports;
using System;

using var port = new SerialPort("COM1", 9600);
Console.WriteLine(port.BaudRate);
```

<a name="entry-csharp-using-system-io-ports-см-также"></a>
### См. также

- [Microsoft Learn · System.IO.Ports](https://learn.microsoft.com/dotnet/api/system.io.ports?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-linq-expressions-interpreter"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter)

<a name="entry-csharp-using-system-linq-expressions-interpreter-using-systemlinqexpressionsinterpreter"></a>
## `using System.Linq.Expressions.Interpreter;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-linq-expressions-interpreter-назначение"></a>
### Назначение

Инфраструктура интерпретатора деревьев выражений.

Основной тип `LightLambda`.

<a name="entry-csharp-using-system-linq-expressions-interpreter-когда-использовать"></a>
### Когда использовать

Когда среда ограничивает генерацию кода, запускайте совместимое дерево через `Compile(preferInterpretation: true)` и проверяйте поведение на целевом рантайме.

<a name="entry-csharp-using-system-linq-expressions-interpreter-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Linq.Expressions.Interpreter;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Linq.Expressions.dll`

<a name="entry-csharp-using-system-linq-expressions-interpreter-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Linq.Expressions.Interpreter;

System.Console.WriteLine(typeof(LightLambda).Name);
```

<a name="entry-csharp-using-system-linq-expressions-interpreter-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Linq.Expressions.Interpreter;
using System;

System.Linq.Expressions.Expression<Func<int>> expr = () => 6 * 7;
Console.WriteLine(expr.Compile(preferInterpretation: true)());
```

<a name="entry-csharp-using-system-linq-expressions-interpreter-см-также"></a>
### См. также

- [Microsoft Learn · System.Linq.Expressions.Interpreter](https://learn.microsoft.com/dotnet/api/system.linq.expressions.interpreter?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-linq-expressions"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions)

<a name="entry-csharp-using-system-linq-expressions-using-systemlinqexpressions"></a>
## `using System.Linq.Expressions;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-linq-expressions-назначение"></a>
### Назначение

Деревья выражений для запросов и составных правил.

Основной тип `Expression`.

<a name="entry-csharp-using-system-linq-expressions-когда-использовать"></a>
### Когда использовать

Храните условие как `Expression<Func<…>>`, если его должен разобрать построитель запросов или если правило нужно сформировать до компиляции делегата.

<a name="entry-csharp-using-system-linq-expressions-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Linq.Expressions;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Linq.Expressions.dll`
- Сборка перенаправляет типы в другую DLL `System.Linq.Expressions.dll`

<a name="entry-csharp-using-system-linq-expressions-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Linq.Expressions;

System.Console.WriteLine(typeof(Expression).Name);
```

<a name="entry-csharp-using-system-linq-expressions-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Linq.Expressions;
using System;

Expression<Func<int, bool>> isHealthy = hp => hp >= 40;
Console.WriteLine(isHealthy.Compile()(55));
```

<a name="entry-csharp-using-system-linq-expressions-см-также"></a>
### См. также

- [Microsoft Learn · System.Linq.Expressions](https://learn.microsoft.com/dotnet/api/system.linq.expressions?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-media"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-media)

<a name="entry-csharp-using-system-media-using-systemmedia"></a>
## `using System.Media;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-media-назначение"></a>
### Назначение

Сигналы Windows и воспроизведение WAV.

Основной тип `SoundPlayer`.

<a name="entry-csharp-using-system-media-когда-использовать"></a>
### Когда использовать

Установите `SoundPlayer.SoundLocation`, когда Windows-приложению нужен короткий WAV-сигнал, а воспроизведение должно запускаться отдельным явным действием.

<a name="entry-csharp-using-system-media-подключение-в-движке"></a>
### Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.Media;`
- Сборки `System.Windows.Extensions.dll`
- Сборка перенаправляет типы в другую DLL `System.Windows.Extensions.dll`

<a name="entry-csharp-using-system-media-короткий-пример--cs"></a>
### Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.Media;

System.Console.WriteLine(typeof(SoundPlayer).Name);
```

<a name="entry-csharp-using-system-media-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Media;
using System;

using var player = new SoundPlayer("notice.wav");
Console.WriteLine(player.SoundLocation);
```

<a name="entry-csharp-using-system-media-см-также"></a>
### См. также

- [Microsoft Learn · System.Media](https://learn.microsoft.com/dotnet/api/system.media?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-cache"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache)

<a name="entry-csharp-using-system-net-cache-using-systemnetcache"></a>
## `using System.Net.Cache;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-cache-назначение"></a>
### Назначение

Политики кэширования старого API WebRequest.

Основной тип `HttpRequestCachePolicy`.

<a name="entry-csharp-using-system-net-cache-когда-использовать"></a>
### Когда использовать

В старом коде с `WebRequest` используйте `HttpRequestCachePolicy`, чтобы при диагностике проверить режим повторной загрузки ресурса.

<a name="entry-csharp-using-system-net-cache-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Net.Cache;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Net.Primitives.dll`, `System.Net.Requests.dll`
- Сборка перенаправляет типы в другую DLL `System.Net.Primitives.dll`, `System.Net.Requests.dll`

<a name="entry-csharp-using-system-net-cache-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Net.Cache;

System.Console.WriteLine(typeof(HttpRequestCachePolicy).Name);
```

<a name="entry-csharp-using-system-net-cache-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Net.Cache;
using System;

var policy = new HttpRequestCachePolicy(HttpRequestCacheLevel.Reload);
Console.WriteLine(policy.Level);
```

<a name="entry-csharp-using-system-net-cache-см-также"></a>
### См. также

- [Microsoft Learn · System.Net.Cache](https://learn.microsoft.com/dotnet/api/system.net.cache?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-http-headers"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers)

<a name="entry-csharp-using-system-net-http-headers-using-systemnethttpheaders"></a>
## `using System.Net.Http.Headers;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-http-headers-назначение"></a>
### Назначение

Чтение и формирование типизированных HTTP-заголовков.

Основной тип `MediaTypeHeaderValue`.

<a name="entry-csharp-using-system-net-http-headers-когда-использовать"></a>
### Когда использовать

Используйте `MediaTypeHeaderValue`, чтобы отдельно прочитать тип содержимого и кодировку из полученного `Content-Type`.

<a name="entry-csharp-using-system-net-http-headers-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Net.Http.Headers;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Net.Http.dll`
- Сборка перенаправляет типы в другую DLL `System.Net.Http.dll`

<a name="entry-csharp-using-system-net-http-headers-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Net.Http.Headers;

System.Console.WriteLine(typeof(MediaTypeHeaderValue).Name);
```

<a name="entry-csharp-using-system-net-http-headers-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Net.Http.Headers;
using System;

var type = MediaTypeHeaderValue.Parse("application/json; charset=utf-8");
Console.WriteLine(type.CharSet);
```

<a name="entry-csharp-using-system-net-http-headers-см-также"></a>
### См. также

- [Microsoft Learn · System.Net.Http.Headers](https://learn.microsoft.com/dotnet/api/system.net.http.headers?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-http-json"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json)

<a name="entry-csharp-using-system-net-http-json-using-systemnethttpjson"></a>
## `using System.Net.Http.Json;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-http-json-назначение"></a>
### Назначение

Сериализация тела HTTP-запроса и чтение JSON-ответа.

Основной тип `JsonContent`.

<a name="entry-csharp-using-system-net-http-json-когда-использовать"></a>
### Когда использовать

Соберите `JsonContent.Create`, когда DTO нужно преобразовать в JSON-тело HTTP-запроса и проверить формат перед отправкой.

<a name="entry-csharp-using-system-net-http-json-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Net.Http.Json;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Net.Http.Json.dll`

<a name="entry-csharp-using-system-net-http-json-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Net.Http.Json;

System.Console.WriteLine(typeof(JsonContent).Name);
```

<a name="entry-csharp-using-system-net-http-json-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Net.Http.Json;
using System;

using var content = JsonContent.Create(new { Count = 3 });
Console.WriteLine(await content.ReadAsStringAsync());
```

<a name="entry-csharp-using-system-net-http-json-см-также"></a>
### См. также

- [Microsoft Learn · System.Net.Http.Json](https://learn.microsoft.com/dotnet/api/system.net.http.json?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-http-metrics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics)

<a name="entry-csharp-using-system-net-http-metrics-using-systemnethttpmetrics"></a>
## `using System.Net.Http.Metrics;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-http-metrics-назначение"></a>
### Назначение

Дополнительные метки для метрик HTTP-клиента.

Основной тип `HttpMetricsEnrichmentContext`.

<a name="entry-csharp-using-system-net-http-metrics-когда-использовать"></a>
### Когда использовать

Добавляйте к метрикам запроса метку с ограниченным набором значений, например название функции приложения, через `HttpMetricsEnrichmentContext`.

<a name="entry-csharp-using-system-net-http-metrics-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Net.Http.Metrics;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Net.Http.dll`

<a name="entry-csharp-using-system-net-http-metrics-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Net.Http.Metrics;

System.Console.WriteLine(typeof(HttpMetricsEnrichmentContext).Name);
```

<a name="entry-csharp-using-system-net-http-metrics-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Net.Http.Metrics;
using System;

using var request = new System.Net.Http.HttpRequestMessage();
HttpMetricsEnrichmentContext.AddCallback(request, context => context.AddCustomTag("feature", "example"));
Console.WriteLine("metric callback registered");
```

<a name="entry-csharp-using-system-net-http-metrics-см-также"></a>
### См. также

- [Microsoft Learn · System.Net.Http.Metrics](https://learn.microsoft.com/dotnet/api/system.net.http.metrics?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-http"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http)

<a name="entry-csharp-using-system-net-http-using-systemnethttp"></a>
## `using System.Net.Http;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-http-назначение"></a>
### Назначение

HTTP-запросы, ответы, отмена и потоковое чтение.

Основной тип `HttpClient`.

<a name="entry-csharp-using-system-net-http-когда-использовать"></a>
### Когда использовать

Соберите `HttpRequestMessage`, когда клиенту нужно задать метод, адрес или заголовки перед асинхронной отправкой через переиспользуемый `HttpClient`.

<a name="entry-csharp-using-system-net-http-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Net.Http;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Net.Http.dll`
- Сборка перенаправляет типы в другую DLL `System.Net.Http.dll`

<a name="entry-csharp-using-system-net-http-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Net.Http;

System.Console.WriteLine(typeof(HttpClient).Name);
```

<a name="entry-csharp-using-system-net-http-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Net.Http;
using System;

using var request = new HttpRequestMessage(HttpMethod.Get, "https://example.invalid/status");
Console.WriteLine(request.Method);
```

<a name="entry-csharp-using-system-net-http-см-также"></a>
### См. также

- [Microsoft Learn · System.Net.Http](https://learn.microsoft.com/dotnet/api/system.net.http?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-mail"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail)

<a name="entry-csharp-using-system-net-mail-using-systemnetmail"></a>
## `using System.Net.Mail;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-mail-назначение"></a>
### Назначение

Адреса, письма, вложения и классический транспорт SMTP.

Основной тип `MailMessage`.

<a name="entry-csharp-using-system-net-mail-когда-использовать"></a>
### Когда использовать

Создайте `MailMessage`, когда нужно подготовить тему, получателей и тело уведомления для просмотра перед фактической отправкой.

<a name="entry-csharp-using-system-net-mail-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Net.Mail;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Net.Mail.dll`
- Сборка перенаправляет типы в другую DLL `System.Net.Mail.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-mail-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Net.Mail;

System.Console.WriteLine(typeof(MailMessage).Name);
```

<a name="entry-csharp-using-system-net-mail-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Net.Mail;
using System;

using var message = new MailMessage("from@example.invalid", "to@example.invalid", "Test", "Preview");
Console.WriteLine(message.Subject);
```

<a name="entry-csharp-using-system-net-mail-см-также"></a>
### См. также

- [Microsoft Learn · System.Net.Mail](https://learn.microsoft.com/dotnet/api/system.net.mail?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-mime"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime)

<a name="entry-csharp-using-system-net-mime-using-systemnetmime"></a>
## `using System.Net.Mime;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-mime-назначение"></a>
### Назначение

MIME-типы, параметры вложений и кодировки передачи.

Основной тип `ContentType`.

<a name="entry-csharp-using-system-net-mime-когда-использовать"></a>
### Когда использовать

Используйте `ContentType`, чтобы разобрать MIME-тип текстовой части письма и хранить значение `charset` отдельно.

<a name="entry-csharp-using-system-net-mime-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Net.Mime;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Net.Mail.dll`
- Сборка перенаправляет типы в другую DLL `System.Net.Mail.dll`

<a name="entry-csharp-using-system-net-mime-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Net.Mime;

System.Console.WriteLine(typeof(ContentType).Name);
```

<a name="entry-csharp-using-system-net-mime-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Net.Mime;
using System;

var mime = new ContentType("text/plain; charset=utf-8");
Console.WriteLine(mime.MediaType);
```

<a name="entry-csharp-using-system-net-mime-см-также"></a>
### См. также

- [Microsoft Learn · System.Net.Mime](https://learn.microsoft.com/dotnet/api/system.net.mime?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-networkinformation"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation)

<a name="entry-csharp-using-system-net-networkinformation-using-systemnetnetworkinformation"></a>
## `using System.Net.NetworkInformation;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-networkinformation-назначение"></a>
### Назначение

Адреса интерфейсов, состояние сети и локальная статистика.

Основной тип `PhysicalAddress`.

<a name="entry-csharp-using-system-net-networkinformation-когда-использовать"></a>
### Когда использовать

Когда инструменту диагностики нужно проверить формат известного MAC-адреса, разберите его через `PhysicalAddress.Parse` и проверьте длину массива байтов.

<a name="entry-csharp-using-system-net-networkinformation-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Net.NetworkInformation;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Net.NetworkInformation.dll`, `System.Net.Ping.dll`, `System.Net.Primitives.dll`
- Сборка перенаправляет типы в другую DLL `System.Net.NetworkInformation.dll`, `System.Net.Ping.dll`, `System.Net.Primitives.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-networkinformation-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Net.NetworkInformation;

System.Console.WriteLine(typeof(PhysicalAddress).Name);
```

<a name="entry-csharp-using-system-net-networkinformation-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Net.NetworkInformation;
using System;

var local = PhysicalAddress.Parse("02-00-00-00-00-01");
Console.WriteLine(local.GetAddressBytes().Length);
```

<a name="entry-csharp-using-system-net-networkinformation-см-также"></a>
### См. также

- [Microsoft Learn · System.Net.NetworkInformation](https://learn.microsoft.com/dotnet/api/system.net.networkinformation?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-peertopeer-collaboration"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration)

<a name="entry-csharp-using-system-net-peertopeer-collaboration-using-systemnetpeertopeercollaboration"></a>
## `using System.Net.PeerToPeer.Collaboration;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-peertopeer-collaboration-назначение"></a>
### Назначение

Исторические разрешения однорангового взаимодействия.

Основной тип `PeerCollaborationPermission`.

<a name="entry-csharp-using-system-net-peertopeer-collaboration-когда-использовать"></a>
### Когда использовать

Сверяйте тип `PeerCollaborationPermission` при аудите старой Windows-интеграции одноранговых контактов и приглашений.

<a name="entry-csharp-using-system-net-peertopeer-collaboration-подключение-в-движке"></a>
### Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.Net.PeerToPeer.Collaboration;`
- Сборки `System.Security.Permissions.dll`
- Сборка перенаправляет типы в другую DLL `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-peertopeer-collaboration-короткий-пример--cs"></a>
### Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.Net.PeerToPeer.Collaboration;

System.Console.WriteLine(typeof(PeerCollaborationPermission).Name);
```

<a name="entry-csharp-using-system-net-peertopeer-collaboration-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Net.PeerToPeer.Collaboration;
using System;

Console.WriteLine(typeof(PeerCollaborationPermission).Name);
```

<a name="entry-csharp-using-system-net-peertopeer-collaboration-см-также"></a>
### См. также

- [Microsoft Learn · System.Net.PeerToPeer.Collaboration](https://learn.microsoft.com/dotnet/api/system.net.peertopeer.collaboration?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-peertopeer"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer)

<a name="entry-csharp-using-system-net-peertopeer-using-systemnetpeertopeer"></a>
## `using System.Net.PeerToPeer;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-peertopeer-назначение"></a>
### Назначение

Устаревшие разрешения PNRP для старых сборок.

Основной тип `PnrpPermission`.

<a name="entry-csharp-using-system-net-peertopeer-когда-использовать"></a>
### Когда использовать

Проверяйте `PnrpScope` при переносе кода .NET Framework, который регистрировал одноранговые имена через PNRP.

<a name="entry-csharp-using-system-net-peertopeer-подключение-в-движке"></a>
### Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.Net.PeerToPeer;`
- Сборки `System.Security.Permissions.dll`
- Сборка перенаправляет типы в другую DLL `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-peertopeer-короткий-пример--cs"></a>
### Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.Net.PeerToPeer;

System.Console.WriteLine(typeof(PnrpPermission).Name);
```

<a name="entry-csharp-using-system-net-peertopeer-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Net.PeerToPeer;
using System;

var scope = PnrpScope.All;
Console.WriteLine(scope);
```

<a name="entry-csharp-using-system-net-peertopeer-см-также"></a>
### См. также

- [Microsoft Learn · System.Net.PeerToPeer](https://learn.microsoft.com/dotnet/api/system.net.peertopeer?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-quic"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic)

<a name="entry-csharp-using-system-net-quic-using-systemnetquic"></a>
## `using System.Net.Quic;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-quic-назначение"></a>
### Назначение

Соединения QUIC и несколько потоков внутри соединения.

Основной тип `QuicConnection`.

<a name="entry-csharp-using-system-net-quic-когда-использовать"></a>
### Когда использовать

Проверяйте `QuicConnection.IsSupported` перед выбором QUIC на текущей ОС и предусмотрите другой транспорт при отсутствии поддержки.

<a name="entry-csharp-using-system-net-quic-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Net.Quic;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Net.Quic.dll`

<a name="entry-csharp-using-system-net-quic-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Net.Quic;

System.Console.WriteLine(typeof(QuicConnection).Name);
```

<a name="entry-csharp-using-system-net-quic-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Net.Quic;
using System;

Console.WriteLine(QuicConnection.IsSupported);
```

<a name="entry-csharp-using-system-net-quic-см-также"></a>
### См. также

- [Microsoft Learn · System.Net.Quic](https://learn.microsoft.com/dotnet/api/system.net.quic?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-security"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security)

<a name="entry-csharp-using-system-net-security-using-systemnetsecurity"></a>
## `using System.Net.Security;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-security-назначение"></a>
### Назначение

Настройка TLS и аутентификации защищённых потоков.

Основной тип `SslClientAuthenticationOptions`.

<a name="entry-csharp-using-system-net-security-когда-использовать"></a>
### Когда использовать

Задавайте ожидаемое DNS-имя сервера в `SslClientAuthenticationOptions.TargetHost`, когда приложение само управляет клиентским TLS через `SslStream`.

<a name="entry-csharp-using-system-net-security-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Net.Security;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Net.Primitives.dll`, `System.Net.Security.dll`
- Сборка перенаправляет типы в другую DLL `System.Net.Primitives.dll`, `System.Net.Security.dll`

<a name="entry-csharp-using-system-net-security-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Net.Security;

System.Console.WriteLine(typeof(SslClientAuthenticationOptions).Name);
```

<a name="entry-csharp-using-system-net-security-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Net.Security;
using System;

var options = new SslClientAuthenticationOptions { TargetHost = "example.invalid" };
Console.WriteLine(options.TargetHost);
```

<a name="entry-csharp-using-system-net-security-см-также"></a>
### См. также

- [Microsoft Learn · System.Net.Security](https://learn.microsoft.com/dotnet/api/system.net.security?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-serversentevents"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents)

<a name="entry-csharp-using-system-net-serversentevents-using-systemnetserversentevents"></a>
## `using System.Net.ServerSentEvents;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-serversentevents-назначение"></a>
### Назначение

Чтение и формирование потока событий Server-Sent Events.

Основной тип `SseParser`.

<a name="entry-csharp-using-system-net-serversentevents-когда-использовать"></a>
### Когда использовать

Используйте `SseParser`, когда сервер возвращает длительный поток `text/event-stream`, а клиент должен обрабатывать завершённые события по одному.

<a name="entry-csharp-using-system-net-serversentevents-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Net.ServerSentEvents;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Net.ServerSentEvents.dll`

<a name="entry-csharp-using-system-net-serversentevents-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Net.ServerSentEvents;

System.Console.WriteLine(typeof(SseParser).Name);
```

<a name="entry-csharp-using-system-net-serversentevents-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Net.ServerSentEvents;
using System;

using var stream = new System.IO.MemoryStream("data: ready\n\n"u8.ToArray());
foreach (var item in SseParser.Create(stream).Enumerate())
    Console.WriteLine(item.Data);
```

<a name="entry-csharp-using-system-net-serversentevents-см-также"></a>
### См. также

- [Microsoft Learn · System.Net.ServerSentEvents](https://learn.microsoft.com/dotnet/api/system.net.serversentevents?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-sockets"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets)

<a name="entry-csharp-using-system-net-sockets-using-systemnetsockets"></a>
## `using System.Net.Sockets;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-sockets-назначение"></a>
### Назначение

Транспортные точки и низкоуровневые сетевые сокеты.

Основной тип `Socket`.

<a name="entry-csharp-using-system-net-sockets-когда-использовать"></a>
### Когда использовать

Используйте `Socket`, когда протоколу нужно явное управление семейством адресов, типом потока и синхронными или асинхронными операциями TCP.

<a name="entry-csharp-using-system-net-sockets-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Net.Sockets;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Net.Primitives.dll`, `System.Net.Sockets.dll`
- Сборка перенаправляет типы в другую DLL `System.Net.Primitives.dll`, `System.Net.Sockets.dll`

<a name="entry-csharp-using-system-net-sockets-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Net.Sockets;

System.Console.WriteLine(typeof(Socket).Name);
```

<a name="entry-csharp-using-system-net-sockets-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Net.Sockets;
using System;

using var socket = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
Console.WriteLine(socket.SocketType);
```

<a name="entry-csharp-using-system-net-sockets-см-также"></a>
### См. также

- [Microsoft Learn · System.Net.Sockets](https://learn.microsoft.com/dotnet/api/system.net.sockets?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-websockets"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets)

<a name="entry-csharp-using-system-net-websockets-using-systemnetwebsockets"></a>
## `using System.Net.WebSockets;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-websockets-назначение"></a>
### Назначение

Соединения WebSocket, сообщения и состояния закрытия.

Основной тип `ClientWebSocket`.

<a name="entry-csharp-using-system-net-websockets-когда-использовать"></a>
### Когда использовать

Проверяйте `ClientWebSocket.State` в клиенте живых обновлений перед чтением или закрытием двунаправленного канала.

<a name="entry-csharp-using-system-net-websockets-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Net.WebSockets;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Net.HttpListener.dll`, `System.Net.WebSockets.Client.dll`, `System.Net.WebSockets.dll`
- Сборка перенаправляет типы в другую DLL `System.Net.HttpListener.dll`, `System.Net.WebSockets.Client.dll`, `System.Net.WebSockets.dll`

<a name="entry-csharp-using-system-net-websockets-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Net.WebSockets;

System.Console.WriteLine(typeof(ClientWebSocket).Name);
```

<a name="entry-csharp-using-system-net-websockets-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Net.WebSockets;
using System;

using var socket = new ClientWebSocket();
Console.WriteLine(socket.State);
```

<a name="entry-csharp-using-system-net-websockets-см-также"></a>
### См. также

- [Microsoft Learn · System.Net.WebSockets](https://learn.microsoft.com/dotnet/api/system.net.websockets?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net)

<a name="entry-csharp-using-system-net-using-systemnet"></a>
## `using System.Net;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-назначение"></a>
### Назначение

IP-адреса, сетевые точки и параметры соединения.

Основной тип `IPAddress`.

<a name="entry-csharp-using-system-net-когда-использовать"></a>
### Когда использовать

Когда локальная служба должна быть доступна только с этого компьютера, задайте `IPAddress.Loopback` и нужный порт в `IPEndPoint`.

<a name="entry-csharp-using-system-net-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Net;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Net.HttpListener.dll`, `System.Net.NameResolution.dll`, `System.Net.Primitives.dll`, `System.Net.Requests.dll`, `System.Net.WebClient.dll`, `System.Net.WebHeaderCollection.dll`, `System.Net.WebProxy.dll`, `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Net.HttpListener.dll`, `System.Net.NameResolution.dll`, `System.Net.Primitives.dll`, `System.Net.Requests.dll`, `System.Net.WebClient.dll`, `System.Net.WebHeaderCollection.dll`, `System.Net.WebProxy.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Net;

System.Console.WriteLine(typeof(IPAddress).Name);
```

<a name="entry-csharp-using-system-net-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Net;
using System;

var endpoint = new IPEndPoint(IPAddress.Loopback, 8080);
Console.WriteLine(endpoint.Port);
```

<a name="entry-csharp-using-system-net-см-также"></a>
### См. также

- [Microsoft Learn · System.Net](https://learn.microsoft.com/dotnet/api/system.net?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-numerics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics)

<a name="entry-csharp-using-system-numerics-using-systemnumerics"></a>
## `using System.Numerics;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-numerics-назначение"></a>
### Назначение

Большие целые, комплексные числа и числовые векторы.

Основной тип `BigInteger`.

<a name="entry-csharp-using-system-numerics-когда-использовать"></a>
### Когда использовать

Для счётчика или вычисления, результат которого может выйти за границы `long`, используйте `BigInteger` и проверяйте границы перед обратным преобразованием.

<a name="entry-csharp-using-system-numerics-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Numerics;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`, `System.Runtime.Numerics.dll`
- Сборка перенаправляет типы в другую DLL `System.Numerics.Vectors.dll`, `System.Private.CoreLib.dll`, `System.Runtime.Numerics.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-numerics-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Numerics;

System.Console.WriteLine(typeof(BigInteger).Name);
```

<a name="entry-csharp-using-system-numerics-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Numerics;
using System;

BigInteger total = BigInteger.Pow(2, 80);
Console.WriteLine(total > long.MaxValue);
```

<a name="entry-csharp-using-system-numerics-см-также"></a>
### См. также

- [Microsoft Learn · System.Numerics](https://learn.microsoft.com/dotnet/api/system.numerics?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection-emit"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit)

<a name="entry-csharp-using-system-reflection-emit-using-systemreflectionemit"></a>
## `using System.Reflection.Emit;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-emit-назначение"></a>
### Назначение

Создание методов во время выполнения и генерация IL.

Основной тип `DynamicMethod`.

<a name="entry-csharp-using-system-reflection-emit-когда-использовать"></a>
### Когда использовать

На рантайме с поддержкой генерации кода используйте `DynamicMethod`, когда простой делегат нужно собрать из IL во время выполнения и затем вызывать повторно.

<a name="entry-csharp-using-system-reflection-emit-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Reflection.Emit;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`, `System.Reflection.Emit.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`, `System.Reflection.Emit.ILGeneration.dll`, `System.Reflection.Emit.Lightweight.dll`, `System.Reflection.Emit.dll`, `System.Reflection.Primitives.dll`

<a name="entry-csharp-using-system-reflection-emit-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Reflection.Emit;

System.Console.WriteLine(typeof(DynamicMethod).Name);
```

<a name="entry-csharp-using-system-reflection-emit-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Reflection.Emit;
using System;

var method = new DynamicMethod("Constant", typeof(int), Type.EmptyTypes);
var il = method.GetILGenerator();
il.Emit(OpCodes.Ldc_I4, 42);
il.Emit(OpCodes.Ret);
Console.WriteLine(method.CreateDelegate<Func<int>>()());
```

<a name="entry-csharp-using-system-reflection-emit-см-также"></a>
### См. также

- [Microsoft Learn · System.Reflection.Emit](https://learn.microsoft.com/dotnet/api/system.reflection.emit?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection-metadata-ecma335"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335)

<a name="entry-csharp-using-system-reflection-metadata-ecma335-using-systemreflectionmetadataecma335"></a>
## `using System.Reflection.Metadata.Ecma335;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-metadata-ecma335-назначение"></a>
### Назначение

Построение и разбор таблиц и токенов ECMA-335.

Основной тип `MetadataBuilder`.

<a name="entry-csharp-using-system-reflection-metadata-ecma335-когда-использовать"></a>
### Когда использовать

Для генератора метаданных .NET используйте `MetadataBuilder.GetOrAddString`, чтобы получить дескриптор строки для записи таблицы.

<a name="entry-csharp-using-system-reflection-metadata-ecma335-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Reflection.Metadata.Ecma335;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Reflection.Metadata.dll`

<a name="entry-csharp-using-system-reflection-metadata-ecma335-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Reflection.Metadata.Ecma335;

System.Console.WriteLine(typeof(MetadataBuilder).Name);
```

<a name="entry-csharp-using-system-reflection-metadata-ecma335-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Reflection.Metadata.Ecma335;
using System;

var tables = new MetadataBuilder();
var name = tables.GetOrAddString("Example");
Console.WriteLine(name.IsNil);
```

<a name="entry-csharp-using-system-reflection-metadata-ecma335-см-также"></a>
### См. также

- [Microsoft Learn · System.Reflection.Metadata.Ecma335](https://learn.microsoft.com/dotnet/api/system.reflection.metadata.ecma335?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection-metadata"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata)

<a name="entry-csharp-using-system-reflection-metadata-using-systemreflectionmetadata"></a>
## `using System.Reflection.Metadata;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-metadata-назначение"></a>
### Назначение

Чтение и создание метаданных без запуска целевой сборки.

Основной тип `BlobBuilder`.

<a name="entry-csharp-using-system-reflection-metadata-когда-использовать"></a>
### Когда использовать

Используйте `BlobBuilder`, когда инструмент анализа сборок должен собрать точную последовательность байтов для блока метаданных.

<a name="entry-csharp-using-system-reflection-metadata-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Reflection.Metadata;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`, `System.Reflection.Metadata.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-reflection-metadata-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Reflection.Metadata;

System.Console.WriteLine(typeof(BlobBuilder).Name);
```

<a name="entry-csharp-using-system-reflection-metadata-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Reflection.Metadata;
using System;

var blob = new BlobBuilder();
blob.WriteByte(42);
Console.WriteLine(blob.Count);
```

<a name="entry-csharp-using-system-reflection-metadata-см-также"></a>
### См. также

- [Microsoft Learn · System.Reflection.Metadata](https://learn.microsoft.com/dotnet/api/system.reflection.metadata?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection-portableexecutable"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable)

<a name="entry-csharp-using-system-reflection-portableexecutable-using-systemreflectionportableexecutable"></a>
## `using System.Reflection.PortableExecutable;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-portableexecutable-назначение"></a>
### Назначение

Чтение заголовков PE и CLR у EXE и DLL.

Основной тип `PEReader`.

<a name="entry-csharp-using-system-reflection-portableexecutable-когда-использовать"></a>
### Когда использовать

Для проверки DLL на диске откройте её через `PEReader` и проверьте `HasMetadata` перед чтением таблиц .NET.

<a name="entry-csharp-using-system-reflection-portableexecutable-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Reflection.PortableExecutable;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Reflection.Metadata.dll`

<a name="entry-csharp-using-system-reflection-portableexecutable-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Reflection.PortableExecutable;

System.Console.WriteLine(typeof(PEReader).Name);
```

<a name="entry-csharp-using-system-reflection-portableexecutable-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Reflection.PortableExecutable;
using System;

using var file = System.IO.File.OpenRead(typeof(object).Assembly.Location);
using var pe = new PEReader(file);
Console.WriteLine(pe.HasMetadata);
```

<a name="entry-csharp-using-system-reflection-portableexecutable-см-также"></a>
### См. также

- [Microsoft Learn · System.Reflection.PortableExecutable](https://learn.microsoft.com/dotnet/api/system.reflection.portableexecutable?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection)

<a name="entry-csharp-using-system-reflection-using-systemreflection"></a>
## `using System.Reflection;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-назначение"></a>
### Назначение

Инспекция типов CLR, атрибутов, конструкторов и членов.

Основной тип `BindingFlags`.

<a name="entry-csharp-using-system-reflection-когда-использовать"></a>
### Когда использовать

Когда нужно найти свойство у типа, известного только во время выполнения, используйте `GetProperty` с точными `BindingFlags` и обработайте отсутствие совпадения.

<a name="entry-csharp-using-system-reflection-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Reflection;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Reflection.DispatchProxy.dll`, `System.Reflection.Metadata.dll`, `System.Reflection.TypeExtensions.dll`
- Сборка перенаправляет типы в другую DLL `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Reflection.DispatchProxy.dll`, `System.Reflection.TypeExtensions.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-reflection-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Reflection;

System.Console.WriteLine(typeof(BindingFlags).Name);
```

<a name="entry-csharp-using-system-reflection-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Reflection;
using System;

var property = typeof(string).GetProperty("Length", BindingFlags.Instance | BindingFlags.Public);
Console.WriteLine(property?.PropertyType.Name);
```

<a name="entry-csharp-using-system-reflection-см-также"></a>
### См. также

- [Microsoft Learn · System.Reflection](https://learn.microsoft.com/dotnet/api/system.reflection?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-resources"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources)

<a name="entry-csharp-using-system-resources-using-systemresources"></a>
## `using System.Resources;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-resources-назначение"></a>
### Назначение

Чтение и выбор локализованных ресурсов сборок.

Основной тип `ResourceWriter`.

<a name="entry-csharp-using-system-resources-когда-использовать"></a>
### Когда использовать

Используйте `ResourceWriter`, когда нужно создать бинарный `.resources` с ключами и значениями, например из словаря строк интерфейса.

<a name="entry-csharp-using-system-resources-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Resources;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`, `System.Resources.Writer.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`, `System.Resources.Writer.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-resources-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Resources;

System.Console.WriteLine(typeof(ResourceWriter).Name);
```

<a name="entry-csharp-using-system-resources-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Resources;
using System;

using var data = new System.IO.MemoryStream();
using var writer = new ResourceWriter(data);
writer.AddResource("Message", "Ready");
writer.Generate();
Console.WriteLine(data.Length > 0);
```

<a name="entry-csharp-using-system-resources-см-также"></a>
### См. также

- [Microsoft Learn · System.Resources](https://learn.microsoft.com/dotnet/api/system.resources?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-compilerservices"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices)

<a name="entry-csharp-using-system-runtime-compilerservices-using-systemruntimecompilerservices"></a>
## `using System.Runtime.CompilerServices;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-compilerservices-назначение"></a>
### Назначение

Атрибуты и вспомогательные типы компилятора и CLR.

Основной тип `CallerMemberNameAttribute`.

<a name="entry-csharp-using-system-runtime-compilerservices-когда-использовать"></a>
### Когда использовать

Пометьте необязательный параметр `[CallerMemberName]`, когда вспомогательный метод журнала должен получать имя вызывающего метода автоматически.

<a name="entry-csharp-using-system-runtime-compilerservices-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Runtime.CompilerServices;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Linq.Expressions.dll`, `System.Private.CoreLib.dll`, `System.Runtime.CompilerServices.VisualC.dll`, `System.Runtime.InteropServices.dll`
- Сборка перенаправляет типы в другую DLL `System.Diagnostics.Contracts.dll`, `System.Linq.Expressions.dll`, `System.Private.CoreLib.dll`, `System.Runtime.CompilerServices.VisualC.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-compilerservices-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Runtime.CompilerServices;

System.Console.WriteLine(typeof(CallerMemberNameAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-compilerservices-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.CompilerServices;
using System;

void ShowCaller([CallerMemberName] string caller = "") => Console.WriteLine(caller);
void Update() => ShowCaller();
Update();
```

<a name="entry-csharp-using-system-runtime-compilerservices-см-также"></a>
### См. также

- [Microsoft Learn · System.Runtime.CompilerServices](https://learn.microsoft.com/dotnet/api/system.runtime.compilerservices?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-constrainedexecution"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution)

<a name="entry-csharp-using-system-runtime-constrainedexecution-using-systemruntimeconstrainedexecution"></a>
## `using System.Runtime.ConstrainedExecution;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-constrainedexecution-назначение"></a>
### Назначение

Устаревшие контракты надёжности и метки ограниченного выполнения.

Основной тип `Cer`.

<a name="entry-csharp-using-system-runtime-constrainedexecution-когда-использовать"></a>
### Когда использовать

В коде совместимости проверяйте `Cer` и старые атрибуты надёжности при переносе библиотеки с .NET Framework и сверяйте гарантии целевого рантайма.

<a name="entry-csharp-using-system-runtime-constrainedexecution-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Runtime.ConstrainedExecution;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-constrainedexecution-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Runtime.ConstrainedExecution;

System.Console.WriteLine(typeof(Cer).Name);
```

<a name="entry-csharp-using-system-runtime-constrainedexecution-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.ConstrainedExecution;
using System;

Console.WriteLine(Cer.Success);
```

<a name="entry-csharp-using-system-runtime-constrainedexecution-см-также"></a>
### См. также

- [Microsoft Learn · System.Runtime.ConstrainedExecution](https://learn.microsoft.com/dotnet/api/system.runtime.constrainedexecution?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-exceptionservices"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices)

<a name="entry-csharp-using-system-runtime-exceptionservices-using-systemruntimeexceptionservices"></a>
## `using System.Runtime.ExceptionServices;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-exceptionservices-назначение"></a>
### Назначение

Перенос исключения с сохранением сведений о его возникновении.

Основной тип `ExceptionDispatchInfo`.

<a name="entry-csharp-using-system-runtime-exceptionservices-когда-использовать"></a>
### Когда использовать

Используйте `ExceptionDispatchInfo.Capture`, когда исключение нужно сохранить для последующего повторного выбрасывания с исходным стеком.

<a name="entry-csharp-using-system-runtime-exceptionservices-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Runtime.ExceptionServices;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-exceptionservices-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Runtime.ExceptionServices;

System.Console.WriteLine(typeof(ExceptionDispatchInfo).Name);
```

<a name="entry-csharp-using-system-runtime-exceptionservices-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.ExceptionServices;
using System;

try { throw new InvalidOperationException("example"); }
catch (Exception error)
{
    var captured = ExceptionDispatchInfo.Capture(error);
    Console.WriteLine(captured.SourceException.Message);
}
```

<a name="entry-csharp-using-system-runtime-exceptionservices-см-также"></a>
### См. также

- [Microsoft Learn · System.Runtime.ExceptionServices](https://learn.microsoft.com/dotnet/api/system.runtime.exceptionservices?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-comtypes"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes)

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-using-systemruntimeinteropservicescomtypes"></a>
## `using System.Runtime.InteropServices.ComTypes;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-назначение"></a>
### Назначение

COM-интерфейсы и структуры для взаимодействия с Windows.

Основной тип `STATSTG`.

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-когда-использовать"></a>
### Когда использовать

Когда компонент Windows возвращает `IStream.Stat`, читайте размер его потока из `STATSTG.cbSize`.

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Runtime.InteropServices.ComTypes;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Runtime.InteropServices.ComTypes;

System.Console.WriteLine(typeof(STATSTG).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.InteropServices.ComTypes;
using System;

var storage = new STATSTG { cbSize = 128 };
Console.WriteLine(storage.cbSize);
```

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-см-также"></a>
### См. также

- [Microsoft Learn · System.Runtime.InteropServices.ComTypes](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.comtypes?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-java"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java)

<a name="entry-csharp-using-system-runtime-interopservices-java-using-systemruntimeinteropservicesjava"></a>
## `using System.Runtime.InteropServices.Java;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-java-назначение"></a>
### Назначение

Инфраструктура CLR для взаимодействия с Java.

Основной тип `JavaMarshal`.

<a name="entry-csharp-using-system-runtime-interopservices-java-когда-использовать"></a>
### Когда использовать

Изучайте `JavaMarshal` в платформенном коде, когда адаптер передаёт значения между .NET и Java и целевой рантайм поддерживает этот мост.

<a name="entry-csharp-using-system-runtime-interopservices-java-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Runtime.InteropServices.Java;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-interopservices-java-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Runtime.InteropServices.Java;

System.Console.WriteLine(typeof(JavaMarshal).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-java-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.InteropServices.Java;
using System;

Console.WriteLine(typeof(JavaMarshal).Assembly.GetName().Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-java-см-также"></a>
### См. также

- [Microsoft Learn · System.Runtime.InteropServices.Java](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.java?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-javascript"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript)

<a name="entry-csharp-using-system-runtime-interopservices-javascript-using-systemruntimeinteropservicesjavascript"></a>
## `using System.Runtime.InteropServices.JavaScript;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-javascript-назначение"></a>
### Назначение

Связь .NET и JavaScript в браузере и WebAssembly.

Основной тип `JSImportAttribute`.

<a name="entry-csharp-using-system-runtime-interopservices-javascript-когда-использовать"></a>
### Когда использовать

Добавляйте `JSImport` к подходящему частичному объявлению, когда браузерному приложению .NET нужно вызвать функцию из импортированного JS-модуля.

<a name="entry-csharp-using-system-runtime-interopservices-javascript-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Runtime.InteropServices.JavaScript;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Runtime.InteropServices.JavaScript.dll`

<a name="entry-csharp-using-system-runtime-interopservices-javascript-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Runtime.InteropServices.JavaScript;

System.Console.WriteLine(typeof(JSImportAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-javascript-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.InteropServices.JavaScript;
using System;

Console.WriteLine(typeof(JSImportAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-javascript-см-также"></a>
### См. также

- [Microsoft Learn · System.Runtime.InteropServices.JavaScript](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.javascript?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-marshalling"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling)

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-using-systemruntimeinteropservicesmarshalling"></a>
## `using System.Runtime.InteropServices.Marshalling;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-назначение"></a>
### Назначение

Настройка преобразования данных при переходе в нативный код.

Основной тип `MarshalUsingAttribute`.

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-когда-использовать"></a>
### Когда использовать

Используйте `MarshalUsingAttribute`, когда для параметра нативного вызова нужно явно указать способ преобразования, например кодирование строки в UTF-8.

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Runtime.InteropServices.Marshalling;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Runtime.InteropServices.Marshalling;

System.Console.WriteLine(typeof(MarshalUsingAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.InteropServices.Marshalling;
using System;

var rule = new MarshalUsingAttribute(typeof(Utf8StringMarshaller));
Console.WriteLine(rule.NativeType?.Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-см-также"></a>
### См. также

- [Microsoft Learn · System.Runtime.InteropServices.Marshalling](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.marshalling?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-objectivec"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec)

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-using-systemruntimeinteropservicesobjectivec"></a>
## `using System.Runtime.InteropServices.ObjectiveC;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-назначение"></a>
### Назначение

Отслеживание объектов Objective-C на платформах Apple.

Основной тип `ObjectiveCTrackedTypeAttribute`.

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-когда-использовать"></a>
### Когда использовать

Сверяйте `ObjectiveCTrackedTypeAttribute` в платформенном слое Apple, когда нужно проверить типы, которые рантайм отслеживает при взаимодействии с Objective-C.

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Runtime.InteropServices.ObjectiveC;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Runtime.InteropServices.ObjectiveC;

System.Console.WriteLine(typeof(ObjectiveCTrackedTypeAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.InteropServices.ObjectiveC;
using System;

Console.WriteLine(typeof(ObjectiveCTrackedTypeAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-см-также"></a>
### См. также

- [Microsoft Learn · System.Runtime.InteropServices.ObjectiveC](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.objectivec?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-swift"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift)

<a name="entry-csharp-using-system-runtime-interopservices-swift-using-systemruntimeinteropservicesswift"></a>
## `using System.Runtime.InteropServices.Swift;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-swift-назначение"></a>
### Назначение

Значения для вызовов по соглашению Swift.

Основной тип `SwiftError`.

<a name="entry-csharp-using-system-runtime-interopservices-swift-когда-использовать"></a>
### Когда использовать

Используйте `SwiftError` на границе Swift ABI, когда объявление нативной функции должно представить специальный аргумент ошибки Swift.

<a name="entry-csharp-using-system-runtime-interopservices-swift-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Runtime.InteropServices.Swift;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-interopservices-swift-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Runtime.InteropServices.Swift;

System.Console.WriteLine(typeof(SwiftError).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-swift-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.InteropServices.Swift;
using System;

Console.WriteLine(typeof(SwiftError).IsValueType);
```

<a name="entry-csharp-using-system-runtime-interopservices-swift-см-также"></a>
### См. также

- [Microsoft Learn · System.Runtime.InteropServices.Swift](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.swift?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices)

<a name="entry-csharp-using-system-runtime-interopservices-using-systemruntimeinteropservices"></a>
## `using System.Runtime.InteropServices;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-назначение"></a>
### Назначение

Сведения о платформе и взаимодействие с нативным кодом.

Основной тип `RuntimeInformation`.

<a name="entry-csharp-using-system-runtime-interopservices-когда-использовать"></a>
### Когда использовать

Проверяйте `RuntimeInformation.ProcessArchitecture`, когда приложение должно выбрать сборку нативной библиотеки для архитектуры текущего процесса.

<a name="entry-csharp-using-system-runtime-interopservices-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Runtime.InteropServices;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Collections.Immutable.dll`, `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Text.Json.dll`
- Сборка перенаправляет типы в другую DLL `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-interopservices-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Runtime.InteropServices;

System.Console.WriteLine(typeof(RuntimeInformation).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.InteropServices;
using System;

Console.WriteLine(RuntimeInformation.ProcessArchitecture);
```

<a name="entry-csharp-using-system-runtime-interopservices-см-также"></a>
### См. также

- [Microsoft Learn · System.Runtime.InteropServices](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-intrinsics-arm"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm)

<a name="entry-csharp-using-system-runtime-intrinsics-arm-using-systemruntimeintrinsicsarm"></a>
## `using System.Runtime.Intrinsics.Arm;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-intrinsics-arm-назначение"></a>
### Назначение

Векторные инструкции и возможности ARM.

Основной тип `AdvSimd`.

<a name="entry-csharp-using-system-runtime-intrinsics-arm-когда-использовать"></a>
### Когда использовать

Перед выполнением инструкций ARM Advanced SIMD выбирайте ветку по `AdvSimd.IsSupported` и оставляйте переносимый путь для остального оборудования.

<a name="entry-csharp-using-system-runtime-intrinsics-arm-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Runtime.Intrinsics.Arm;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-intrinsics-arm-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Runtime.Intrinsics.Arm;

System.Console.WriteLine(typeof(AdvSimd).Name);
```

<a name="entry-csharp-using-system-runtime-intrinsics-arm-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.Intrinsics.Arm;
using System;

Console.WriteLine(AdvSimd.IsSupported);
```

<a name="entry-csharp-using-system-runtime-intrinsics-arm-см-также"></a>
### См. также

- [Microsoft Learn · System.Runtime.Intrinsics.Arm](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.arm?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-intrinsics-wasm"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm)

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-using-systemruntimeintrinsicswasm"></a>
## `using System.Runtime.Intrinsics.Wasm;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-назначение"></a>
### Назначение

Упакованные SIMD-инструкции WebAssembly.

Основной тип `PackedSimd`.

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-когда-использовать"></a>
### Когда использовать

При оптимизации браузерного WebAssembly проверяйте `PackedSimd.IsSupported` перед выбором операций с упакованными векторами.

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Runtime.Intrinsics.Wasm;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Runtime.Intrinsics.Wasm;

System.Console.WriteLine(typeof(PackedSimd).Name);
```

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.Intrinsics.Wasm;
using System;

Console.WriteLine(PackedSimd.IsSupported);
```

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-см-также"></a>
### См. также

- [Microsoft Learn · System.Runtime.Intrinsics.Wasm](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.wasm?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-intrinsics-x86"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86)

<a name="entry-csharp-using-system-runtime-intrinsics-x86-using-systemruntimeintrinsicsx86"></a>
## `using System.Runtime.Intrinsics.X86;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-intrinsics-x86-назначение"></a>
### Назначение

Векторные команды и возможности x86 и x64.

Основной тип `Avx2`.

<a name="entry-csharp-using-system-runtime-intrinsics-x86-когда-использовать"></a>
### Когда использовать

Проверяйте `Avx2.IsSupported`, когда цикл обработки данных имеет отдельную ускоренную реализацию AVX2 и переносимый вариант.

<a name="entry-csharp-using-system-runtime-intrinsics-x86-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Runtime.Intrinsics.X86;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-intrinsics-x86-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Runtime.Intrinsics.X86;

System.Console.WriteLine(typeof(Avx2).Name);
```

<a name="entry-csharp-using-system-runtime-intrinsics-x86-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.Intrinsics.X86;
using System;

Console.WriteLine(Avx2.IsSupported);
```

<a name="entry-csharp-using-system-runtime-intrinsics-x86-см-также"></a>
### См. также

- [Microsoft Learn · System.Runtime.Intrinsics.X86](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.x86?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-intrinsics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics)

<a name="entry-csharp-using-system-runtime-intrinsics-using-systemruntimeintrinsics"></a>
## `using System.Runtime.Intrinsics;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-intrinsics-назначение"></a>
### Назначение

Векторы фиксированной ширины для параллельной обработки данных.

Основной тип `Vector128`.

<a name="entry-csharp-using-system-runtime-intrinsics-когда-использовать"></a>
### Когда использовать

Берите `Vector128`, когда оптимизированный цикл обрабатывает несколько однотипных элементов за раз и выигрыш подтверждён замерами.

<a name="entry-csharp-using-system-runtime-intrinsics-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Runtime.Intrinsics;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-intrinsics-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Runtime.Intrinsics;

System.Console.WriteLine(typeof(Vector128).Name);
```

<a name="entry-csharp-using-system-runtime-intrinsics-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.Intrinsics;
using System;

var vector = Vector128.Create(4);
Console.WriteLine(vector.GetElement(0));
```

<a name="entry-csharp-using-system-runtime-intrinsics-см-также"></a>
### См. также

- [Microsoft Learn · System.Runtime.Intrinsics](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-loader"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader)

<a name="entry-csharp-using-system-runtime-loader-using-systemruntimeloader"></a>
## `using System.Runtime.Loader;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-loader-назначение"></a>
### Назначение

Контексты загрузки сборок и разрешения зависимостей.

Основной тип `AssemblyLoadContext`.

<a name="entry-csharp-using-system-runtime-loader-когда-использовать"></a>
### Когда использовать

Проверяйте `AssemblyLoadContext.GetLoadContext`, когда в приложении с плагинами нужно выяснить, в каком контексте загрузилась конкретная сборка.

<a name="entry-csharp-using-system-runtime-loader-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Runtime.Loader;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-loader-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Runtime.Loader;

System.Console.WriteLine(typeof(AssemblyLoadContext).Name);
```

<a name="entry-csharp-using-system-runtime-loader-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.Loader;
using System;

var current = AssemblyLoadContext.GetLoadContext(typeof(object).Assembly);
Console.WriteLine(current?.Name);
```

<a name="entry-csharp-using-system-runtime-loader-см-также"></a>
### См. также

- [Microsoft Learn · System.Runtime.Loader](https://learn.microsoft.com/dotnet/api/system.runtime.loader?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-remoting"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting)

<a name="entry-csharp-using-system-runtime-remoting-using-systemruntimeremoting"></a>
## `using System.Runtime.Remoting;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-remoting-назначение"></a>
### Назначение

Совместимые типы старого .NET Remoting, включая ObjectHandle.

Основной тип `ObjectHandle`.

<a name="entry-csharp-using-system-runtime-remoting-когда-использовать"></a>
### Когда использовать

Вызывайте `ObjectHandle.Unwrap` в коде совместимости, где старый интерфейс активации всё ещё возвращает обёрнутое значение.

<a name="entry-csharp-using-system-runtime-remoting-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Runtime.Remoting;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-remoting-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Runtime.Remoting;

System.Console.WriteLine(typeof(ObjectHandle).Name);
```

<a name="entry-csharp-using-system-runtime-remoting-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.Remoting;
using System;

var handle = new ObjectHandle("hello");
Console.WriteLine(handle.Unwrap());
```

<a name="entry-csharp-using-system-runtime-remoting-см-также"></a>
### См. также

- [Microsoft Learn · System.Runtime.Remoting](https://learn.microsoft.com/dotnet/api/system.runtime.remoting?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization-datacontracts"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts)

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-using-systemruntimeserializationdatacontracts"></a>
## `using System.Runtime.Serialization.DataContracts;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-назначение"></a>
### Назначение

Инфраструктура метаданных контрактов сериализации.

Основной тип `DataContract`.

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-когда-использовать"></a>
### Когда использовать

Проверяйте тип `DataContract`, когда исследуете реализацию сериализации или совместимость сборки с внутренним представлением контрактов.

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Runtime.Serialization.DataContracts;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.DataContractSerialization.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.DataContractSerialization.dll`

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Runtime.Serialization.DataContracts;

System.Console.WriteLine(typeof(DataContract).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.Serialization.DataContracts;
using System;

Console.WriteLine(typeof(DataContract).FullName);
```

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-см-также"></a>
### См. также

- [Microsoft Learn · System.Runtime.Serialization.DataContracts](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.datacontracts?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization-formatters-binary"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary)

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-using-systemruntimeserializationformattersbinary"></a>
## `using System.Runtime.Serialization.Formatters.Binary;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-назначение"></a>
### Назначение

Устаревший BinaryFormatter, важный при миграции старого кода.

Основной тип `BinaryFormatter`.

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-когда-использовать"></a>
### Когда использовать

Ищите упоминания `BinaryFormatter` при миграции старого формата и планируйте замену на поддерживаемую сериализацию со схемой.

В .NET 10 штатные методы сериализации BinaryFormatter завершаются PlatformNotSupportedException.

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Runtime.Serialization.Formatters.Binary;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Runtime.Serialization.Formatters.dll`
- Сборка перенаправляет типы в другую DLL `System.Runtime.Serialization.Formatters.dll`

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Runtime.Serialization.Formatters.Binary;

#pragma warning disable SYSLIB0011
System.Console.WriteLine(typeof(BinaryFormatter).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.Serialization.Formatters.Binary;
using System;

#pragma warning disable SYSLIB0011
Console.WriteLine(typeof(BinaryFormatter).Name);
#pragma warning restore SYSLIB0011
```

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-см-также"></a>
### См. также

- [Microsoft Learn · BinaryFormatter](https://learn.microsoft.com/dotnet/standard/serialization/binaryformatter-migration-guide)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization-formatters"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters)

<a name="entry-csharp-using-system-runtime-serialization-formatters-using-systemruntimeserializationformatters"></a>
## `using System.Runtime.Serialization.Formatters;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-formatters-назначение"></a>
### Назначение

Совместимые перечисления старых форматтеров.

Основной тип `TypeFilterLevel`.

<a name="entry-csharp-using-system-runtime-serialization-formatters-когда-использовать"></a>
### Когда использовать

Рассматривайте `TypeFilterLevel` как часть исторических настроек форматера при миграции старых данных.

<a name="entry-csharp-using-system-runtime-serialization-formatters-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Runtime.Serialization.Formatters;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Runtime.Serialization.Formatters.dll`
- Сборка перенаправляет типы в другую DLL `System.Runtime.Serialization.Formatters.dll`

<a name="entry-csharp-using-system-runtime-serialization-formatters-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Runtime.Serialization.Formatters;

System.Console.WriteLine(typeof(TypeFilterLevel).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-formatters-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.Serialization.Formatters;
using System;

Console.WriteLine(typeof(TypeFilterLevel).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-formatters-см-также"></a>
### См. также

- [Microsoft Learn · System.Runtime.Serialization.Formatters](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.formatters?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization-json"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json)

<a name="entry-csharp-using-system-runtime-serialization-json-using-systemruntimeserializationjson"></a>
## `using System.Runtime.Serialization.Json;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-json-назначение"></a>
### Назначение

JSON-сериализация для кода с контрактами данных.

Основной тип `DataContractJsonSerializer`.

<a name="entry-csharp-using-system-runtime-serialization-json-когда-использовать"></a>
### Когда использовать

Используйте `DataContractJsonSerializer` для совместимости с клиентом, который уже ожидает JSON, сформированный прежним контрактом данных.

<a name="entry-csharp-using-system-runtime-serialization-json-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Runtime.Serialization.Json;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.DataContractSerialization.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Json.dll`

<a name="entry-csharp-using-system-runtime-serialization-json-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Runtime.Serialization.Json;

System.Console.WriteLine(typeof(DataContractJsonSerializer).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-json-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.Serialization.Json;
using System;

using var data = new System.IO.MemoryStream();
var serializer = new DataContractJsonSerializer(typeof(int));
serializer.WriteObject(data, 42);
Console.WriteLine(System.Text.Encoding.UTF8.GetString(data.ToArray()));
```

<a name="entry-csharp-using-system-runtime-serialization-json-см-также"></a>
### См. также

- [Microsoft Learn · System.Runtime.Serialization.Json](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.json?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization)

<a name="entry-csharp-using-system-runtime-serialization-using-systemruntimeserialization"></a>
## `using System.Runtime.Serialization;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-назначение"></a>
### Назначение

Сериализация объектов по контрактам данных.

Основной тип `DataContractSerializer`.

<a name="entry-csharp-using-system-runtime-serialization-когда-использовать"></a>
### Когда использовать

Используйте `DataContractSerializer`, когда два компонента уже используют общий XML-контракт и нужно записать и восстановить типизированное значение.

<a name="entry-csharp-using-system-runtime-serialization-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Runtime.Serialization;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`, `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Formatters.dll`, `System.Runtime.Serialization.Primitives.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`, `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Formatters.dll`, `System.Runtime.Serialization.Json.dll`, `System.Runtime.Serialization.Primitives.dll`, `System.Runtime.Serialization.Schema.dll`, `System.Runtime.Serialization.Xml.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-serialization-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Runtime.Serialization;

System.Console.WriteLine(typeof(DataContractSerializer).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.Serialization;
using System;

using var data = new System.IO.MemoryStream();
var serializer = new DataContractSerializer(typeof(int));
serializer.WriteObject(data, 42);
data.Position = 0;
Console.WriteLine(serializer.ReadObject(data));
```

<a name="entry-csharp-using-system-runtime-serialization-см-также"></a>
### См. также

- [Microsoft Learn · System.Runtime.Serialization](https://learn.microsoft.com/dotnet/api/system.runtime.serialization?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-versioning"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning)

<a name="entry-csharp-using-system-runtime-versioning-using-systemruntimeversioning"></a>
## `using System.Runtime.Versioning;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-versioning-назначение"></a>
### Назначение

Атрибуты целевой платформы и требований совместимости.

Основной тип `TargetFrameworkAttribute`.

<a name="entry-csharp-using-system-runtime-versioning-когда-использовать"></a>
### Когда использовать

Разбирайте строку через `FrameworkName`, когда инструменту нужно определить целевой фреймворк и версию из метаданных сборки.

<a name="entry-csharp-using-system-runtime-versioning-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Runtime.Versioning;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-versioning-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Runtime.Versioning;

System.Console.WriteLine(typeof(TargetFrameworkAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-versioning-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.Versioning;
using System;

var framework = new FrameworkName(".NETCoreApp,Version=v10.0");
Console.WriteLine(framework.Version.Major);
```

<a name="entry-csharp-using-system-runtime-versioning-см-также"></a>
### См. также

- [Microsoft Learn · System.Runtime.Versioning](https://learn.microsoft.com/dotnet/api/system.runtime.versioning?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime)

<a name="entry-csharp-using-system-runtime-using-systemruntime"></a>
## `using System.Runtime;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-назначение"></a>
### Назначение

Характеристики CLR и настройки сборщика мусора.

Основной тип `GCSettings`.

<a name="entry-csharp-using-system-runtime-когда-использовать"></a>
### Когда использовать

Выводите `GCSettings.IsServerGC` в диагностике производительности, когда нужно сравнить фактический режим сборщика мусора процесса со стендом.

<a name="entry-csharp-using-system-runtime-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Runtime;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Runtime;

System.Console.WriteLine(typeof(GCSettings).Name);
```

<a name="entry-csharp-using-system-runtime-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime;
using System;

Console.WriteLine(GCSettings.IsServerGC);
```

<a name="entry-csharp-using-system-runtime-см-также"></a>
### См. также

- [Microsoft Learn · System.Runtime](https://learn.microsoft.com/dotnet/api/system.runtime?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-accesscontrol"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol)

<a name="entry-csharp-using-system-security-accesscontrol-using-systemsecurityaccesscontrol"></a>
## `using System.Security.AccessControl;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-accesscontrol-назначение"></a>
### Назначение

Списки доступа Windows, права и правила разрешений.

Основной тип `AccessControlType`.

<a name="entry-csharp-using-system-security-accesscontrol-когда-использовать"></a>
### Когда использовать

Используйте `AccessControlType` в правиле доступа Windows, чтобы задать разрешение или запрет для конкретной учётной записи.

<a name="entry-csharp-using-system-security-accesscontrol-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Security.AccessControl;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `Microsoft.Win32.Registry.dll`, `System.IO.FileSystem.AccessControl.dll`, `System.Security.AccessControl.dll`, `System.Threading.AccessControl.dll`
- Сборка перенаправляет типы в другую DLL `Microsoft.Win32.Registry.dll`, `System.IO.FileSystem.AccessControl.dll`, `System.Security.AccessControl.dll`, `System.Threading.AccessControl.dll`

<a name="entry-csharp-using-system-security-accesscontrol-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Security.AccessControl;

System.Console.WriteLine(typeof(AccessControlType).Name);
```

<a name="entry-csharp-using-system-security-accesscontrol-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Security.AccessControl;
using System;

var access = AccessControlType.Allow;
Console.WriteLine(access);
```

<a name="entry-csharp-using-system-security-accesscontrol-см-также"></a>
### См. также

- [Microsoft Learn · System.Security.AccessControl](https://learn.microsoft.com/dotnet/api/system.security.accesscontrol?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-authentication-extendedprotection"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection)

<a name="entry-csharp-using-system-security-authentication-extendedprotection-using-systemsecurityauthenticationextendedprotection"></a>
## `using System.Security.Authentication.ExtendedProtection;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-authentication-extendedprotection-назначение"></a>
### Назначение

Привязка канала и расширенные политики аутентификации.

Основной тип `ExtendedProtectionPolicy`.

<a name="entry-csharp-using-system-security-authentication-extendedprotection-когда-использовать"></a>
### Когда использовать

Проверяйте `ExtendedProtectionPolicy` при сопровождении службы Windows с интегрированной аутентификацией, чтобы выяснить требования к привязке канала.

<a name="entry-csharp-using-system-security-authentication-extendedprotection-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Security.Authentication.ExtendedProtection;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.ComponentModel.TypeConverter.dll`, `System.Net.Primitives.dll`, `System.Net.Security.dll`
- Сборка перенаправляет типы в другую DLL `System.ComponentModel.TypeConverter.dll`, `System.Net.Primitives.dll`, `System.Net.Security.dll`

<a name="entry-csharp-using-system-security-authentication-extendedprotection-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Security.Authentication.ExtendedProtection;

System.Console.WriteLine(typeof(ExtendedProtectionPolicy).Name);
```

<a name="entry-csharp-using-system-security-authentication-extendedprotection-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Security.Authentication.ExtendedProtection;
using System;

var policy = new ExtendedProtectionPolicy(PolicyEnforcement.Never);
Console.WriteLine(policy.PolicyEnforcement);
```

<a name="entry-csharp-using-system-security-authentication-extendedprotection-см-также"></a>
### См. также

- [Microsoft Learn · System.Security.Authentication.ExtendedProtection](https://learn.microsoft.com/dotnet/api/system.security.authentication.extendedprotection?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-authentication"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication)

<a name="entry-csharp-using-system-security-authentication-using-systemsecurityauthentication"></a>
## `using System.Security.Authentication;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-authentication-назначение"></a>
### Назначение

Исключения аутентификации и обозначения протоколов TLS.

Основной тип `SslProtocols`.

<a name="entry-csharp-using-system-security-authentication-когда-использовать"></a>
### Когда использовать

Оставляйте `SslProtocols.None` в современном TLS-клиенте, когда выбор поддерживаемой версии TLS должна выполнить платформа по системной политике.

<a name="entry-csharp-using-system-security-authentication-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Security.Authentication;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Net.Primitives.dll`, `System.Net.Security.dll`
- Сборка перенаправляет типы в другую DLL `System.Net.Primitives.dll`, `System.Net.Security.dll`

<a name="entry-csharp-using-system-security-authentication-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Security.Authentication;

System.Console.WriteLine(typeof(SslProtocols).Name);
```

<a name="entry-csharp-using-system-security-authentication-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Security.Authentication;
using System;

var protocols = SslProtocols.None;
Console.WriteLine(protocols);
```

<a name="entry-csharp-using-system-security-authentication-см-также"></a>
### См. также

- [Microsoft Learn · System.Security.Authentication](https://learn.microsoft.com/dotnet/api/system.security.authentication?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-claims"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims)

<a name="entry-csharp-using-system-security-claims-using-systemsecurityclaims"></a>
## `using System.Security.Claims;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-claims-назначение"></a>
### Назначение

Утверждения, удостоверения и субъекты для проверки доступа.

Основной тип `Claim`.

<a name="entry-csharp-using-system-security-claims-когда-использовать"></a>
### Когда использовать

После успешной проверки личности используйте `Claim` и `ClaimsIdentity` для представления подтверждённого имени или другого свойства пользователя.

<a name="entry-csharp-using-system-security-claims-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Security.Claims;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Security.Claims.dll`
- Сборка перенаправляет типы в другую DLL `System.Security.Claims.dll`

<a name="entry-csharp-using-system-security-claims-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Security.Claims;

System.Console.WriteLine(typeof(Claim).Name);
```

<a name="entry-csharp-using-system-security-claims-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Security.Claims;
using System;

var identity = new ClaimsIdentity(new[] { new Claim(ClaimTypes.Name, "Example") }, "Demo");
Console.WriteLine(identity.Name);
```

<a name="entry-csharp-using-system-security-claims-см-также"></a>
### См. также

- [Microsoft Learn · System.Security.Claims](https://learn.microsoft.com/dotnet/api/system.security.claims?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-cryptography-pkcs"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs)

<a name="entry-csharp-using-system-security-cryptography-pkcs-using-systemsecuritycryptographypkcs"></a>
## `using System.Security.Cryptography.Pkcs;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-cryptography-pkcs-назначение"></a>
### Назначение

Подписанные и зашифрованные контейнеры CMS/PKCS #7.

Основной тип `SignedCms`.

<a name="entry-csharp-using-system-security-cryptography-pkcs-когда-использовать"></a>
### Когда использовать

Используйте `SignedCms`, когда интеграция обменивается контейнерами CMS или PKCS#7 и требуется проверить подпись полученного содержимого.

<a name="entry-csharp-using-system-security-cryptography-pkcs-подключение-в-движке"></a>
### Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.Security.Cryptography.Pkcs;`
- Сборки `System.Security.Cryptography.Pkcs.dll`
- Сборка перенаправляет типы в другую DLL `System.Security.Cryptography.Pkcs.dll`

<a name="entry-csharp-using-system-security-cryptography-pkcs-короткий-пример--cs"></a>
### Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.Security.Cryptography.Pkcs;

System.Console.WriteLine(typeof(SignedCms).Name);
```

<a name="entry-csharp-using-system-security-cryptography-pkcs-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Security.Cryptography.Pkcs;
using System;

var cms = new SignedCms(new ContentInfo("sample"u8.ToArray()));
Console.WriteLine(cms.ContentInfo.Content.Length);
```

<a name="entry-csharp-using-system-security-cryptography-pkcs-см-также"></a>
### См. также

- [Microsoft Learn · System.Security.Cryptography.Pkcs](https://learn.microsoft.com/dotnet/api/system.security.cryptography.pkcs?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-cryptography-x509certificates"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates)

<a name="entry-csharp-using-system-security-cryptography-x509certificates-using-systemsecuritycryptographyx509certificates"></a>
## `using System.Security.Cryptography.X509Certificates;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-cryptography-x509certificates-назначение"></a>
### Назначение

Сертификаты X.509, запросы и цепочки доверия.

Основной тип `X509Certificate2`.

<a name="entry-csharp-using-system-security-cryptography-x509certificates-когда-использовать"></a>
### Когда использовать

Используйте `X500DistinguishedName`, когда нужно представить или просмотреть имя субъекта X.509 перед проверкой сертификата.

<a name="entry-csharp-using-system-security-cryptography-x509certificates-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Security.Cryptography.X509Certificates;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Security.Cryptography.dll`
- Сборка перенаправляет типы в другую DLL `System.Security.Cryptography.dll`, `System.Windows.Extensions.dll`

<a name="entry-csharp-using-system-security-cryptography-x509certificates-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Security.Cryptography.X509Certificates;

System.Console.WriteLine(typeof(X509Certificate2).Name);
```

<a name="entry-csharp-using-system-security-cryptography-x509certificates-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Security.Cryptography.X509Certificates;
using System;

var subject = new X500DistinguishedName("CN=Example");
Console.WriteLine(subject.Name);
```

<a name="entry-csharp-using-system-security-cryptography-x509certificates-см-также"></a>
### См. также

- [Microsoft Learn · System.Security.Cryptography.X509Certificates](https://learn.microsoft.com/dotnet/api/system.security.cryptography.x509certificates?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-cryptography-xml"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml)

<a name="entry-csharp-using-system-security-cryptography-xml-using-systemsecuritycryptographyxml"></a>
## `using System.Security.Cryptography.Xml;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-cryptography-xml-назначение"></a>
### Назначение

Форматы подписи и шифрования XML-документов.

Основной тип `SignedXml`.

<a name="entry-csharp-using-system-security-cryptography-xml-когда-использовать"></a>
### Когда использовать

Создавайте `Reference` с идентификатором элемента, когда XML-подпись должна покрывать определённую часть документа.

<a name="entry-csharp-using-system-security-cryptography-xml-подключение-в-движке"></a>
### Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.Security.Cryptography.Xml;`
- Сборки `System.Security.Cryptography.Xml.dll`
- Сборка перенаправляет типы в другую DLL `System.Security.Cryptography.Pkcs.dll`, `System.Security.Cryptography.Xml.dll`

<a name="entry-csharp-using-system-security-cryptography-xml-короткий-пример--cs"></a>
### Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.Security.Cryptography.Xml;

System.Console.WriteLine(typeof(SignedXml).Name);
```

<a name="entry-csharp-using-system-security-cryptography-xml-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Security.Cryptography.Xml;
using System;

var reference = new System.Security.Cryptography.Xml.Reference("#message");
Console.WriteLine(reference.Uri);
```

<a name="entry-csharp-using-system-security-cryptography-xml-см-также"></a>
### См. также

- [Microsoft Learn · System.Security.Cryptography.Xml](https://learn.microsoft.com/dotnet/api/system.security.cryptography.xml?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-cryptography"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography)

<a name="entry-csharp-using-system-security-cryptography-using-systemsecuritycryptography"></a>
## `using System.Security.Cryptography;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-cryptography-назначение"></a>
### Назначение

Хеширование, криптографическая случайность и примитивы шифрования.

Основной тип `SHA256`.

<a name="entry-csharp-using-system-security-cryptography-когда-использовать"></a>
### Когда использовать

Используйте `SHA256.HashData`, когда нужно вычислить контрольный отпечаток байтов и сравнить его с ожидаемым значением из доверенного источника.

<a name="entry-csharp-using-system-security-cryptography-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Security.Cryptography;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`, `System.Security.Cryptography.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Cryptography.Pkcs.dll`, `System.Security.Cryptography.ProtectedData.dll`, `System.Security.Cryptography.dll`

<a name="entry-csharp-using-system-security-cryptography-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Security.Cryptography;

System.Console.WriteLine(typeof(SHA256).Name);
```

<a name="entry-csharp-using-system-security-cryptography-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Security.Cryptography;
using System;

byte[] digest = SHA256.HashData("sample"u8);
Console.WriteLine(Convert.ToHexString(digest));
```

<a name="entry-csharp-using-system-security-cryptography-см-также"></a>
### См. также

- [Microsoft Learn · System.Security.Cryptography](https://learn.microsoft.com/dotnet/api/system.security.cryptography?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-permissions"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions)

<a name="entry-csharp-using-system-security-permissions-using-systemsecuritypermissions"></a>
## `using System.Security.Permissions;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-permissions-назначение"></a>
### Назначение

Атрибуты старой системы Code Access Security.

Основной тип `SecurityPermissionAttribute`.

<a name="entry-csharp-using-system-security-permissions-когда-использовать"></a>
### Когда использовать

Ищите `SecurityPermissionAttribute` при миграции с .NET Framework, чтобы найти код, опиравшийся на старые разрешения Code Access Security.

<a name="entry-csharp-using-system-security-permissions-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Security.Permissions;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-security-permissions-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Security.Permissions;

System.Console.WriteLine(typeof(SecurityPermissionAttribute).Name);
```

<a name="entry-csharp-using-system-security-permissions-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Security.Permissions;
using System;

#pragma warning disable SYSLIB0003
Console.WriteLine(typeof(SecurityPermissionAttribute).Name);
#pragma warning restore SYSLIB0003
```

<a name="entry-csharp-using-system-security-permissions-см-также"></a>
### См. также

- [Microsoft Learn · System.Security.Permissions](https://learn.microsoft.com/dotnet/api/system.security.permissions?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-policy"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy)

<a name="entry-csharp-using-system-security-policy-using-systemsecuritypolicy"></a>
## `using System.Security.Policy;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-policy-назначение"></a>
### Назначение

Исторические объекты свидетельств для политик доверия .NET Framework.

Основной тип `Evidence`.

<a name="entry-csharp-using-system-security-policy-когда-использовать"></a>
### Когда использовать

Проверяйте `Evidence` при аудите старого механизма Code Access Security, особенно там, где политика зависела от происхождения сборки.

<a name="entry-csharp-using-system-security-policy-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Security.Policy;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Security.AccessControl.dll`
- Сборка перенаправляет типы в другую DLL `System.Security.AccessControl.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-security-policy-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Security.Policy;

System.Console.WriteLine(typeof(Evidence).Name);
```

<a name="entry-csharp-using-system-security-policy-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Security.Policy;
using System;

Console.WriteLine(typeof(Evidence).Name);
```

<a name="entry-csharp-using-system-security-policy-см-также"></a>
### См. также

- [Microsoft Learn · System.Security.Policy](https://learn.microsoft.com/dotnet/api/system.security.policy?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-principal"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal)

<a name="entry-csharp-using-system-security-principal-using-systemsecurityprincipal"></a>
## `using System.Security.Principal;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-principal-назначение"></a>
### Назначение

Удостоверения, имена и принадлежность к ролям.

Основной тип `GenericPrincipal`.

<a name="entry-csharp-using-system-security-principal-когда-использовать"></a>
### Когда использовать

Используйте `GenericPrincipal.IsInRole`, когда подсистеме авторизации уже передали подтверждённую личность и список ролей для проверки доступа.

<a name="entry-csharp-using-system-security-principal-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Security.Principal;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`, `System.Security.Claims.dll`, `System.Security.Principal.Windows.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Claims.dll`, `System.Security.Principal.Windows.dll`

<a name="entry-csharp-using-system-security-principal-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Security.Principal;

System.Console.WriteLine(typeof(GenericPrincipal).Name);
```

<a name="entry-csharp-using-system-security-principal-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Security.Principal;
using System;

var principal = new GenericPrincipal(new GenericIdentity("Example"), new[] { "Reader" });
Console.WriteLine(principal.IsInRole("Reader"));
```

<a name="entry-csharp-using-system-security-principal-см-также"></a>
### См. также

- [Microsoft Learn · System.Security.Principal](https://learn.microsoft.com/dotnet/api/system.security.principal?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security)

<a name="entry-csharp-using-system-security-using-systemsecurity"></a>
## `using System.Security;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-назначение"></a>
### Назначение

Исключения безопасности и исторические контракты доверия.

Основной тип `SecurityException`.

<a name="entry-csharp-using-system-security-когда-использовать"></a>
### Когда использовать

Перехватывайте `SecurityException`, когда библиотека сообщает об отказе в доступе и приложению нужно вывести понятную ошибку или записать её в журнал.

<a name="entry-csharp-using-system-security-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Security;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-security-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Security;

System.Console.WriteLine(typeof(SecurityException).Name);
```

<a name="entry-csharp-using-system-security-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Security;
using System;

var error = new SecurityException("Example access refusal");
Console.WriteLine(error.Message);
```

<a name="entry-csharp-using-system-security-см-также"></a>
### См. также

- [Microsoft Learn · System.Security](https://learn.microsoft.com/dotnet/api/system.security?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


