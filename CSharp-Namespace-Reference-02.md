# Простори імен C# 2

<a name="entry-csharp-using-system-data-sql"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sql) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sql) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql)

<a name="entry-csharp-using-system-data-sql-using-systemdatasql"></a>
## `using System.Data.Sql;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-data-sql-призначення"></a>
### Призначення

Метадані запитів сповіщень традиційного SQL Server API.

Основний тип `SqlNotificationRequest`.

<a name="entry-csharp-using-system-data-sql-коли-використовувати"></a>
### Коли використовувати

Читання параметрів сповіщення перед його зв’язуванням із командою SQL Server.

<a name="entry-csharp-using-system-data-sql-підключення-в-рушії"></a>
### Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.Data.Sql;`
- Збірки `System.Data.SqlClient.dll`
- Збірка перенаправляє типи до іншої DLL `System.Data.SqlClient.dll`

<a name="entry-csharp-using-system-data-sql-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.Data.Sql;

System.Console.WriteLine(typeof(SqlNotificationRequest).Name);
```

<a name="entry-csharp-using-system-data-sql-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Data.Sql;

var request = new SqlNotificationRequest { Timeout = 30 };
Console.WriteLine(request.Timeout);
```

<a name="entry-csharp-using-system-data-sql-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Data.Sql](https://learn.microsoft.com/dotnet/api/system.data.sql?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sql?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-data-sqlclient"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sqlclient) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sqlclient) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient)

<a name="entry-csharp-using-system-data-sqlclient-using-systemdatasqlclient"></a>
## `using System.Data.SqlClient;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-data-sqlclient-призначення"></a>
### Призначення

Колишній провайдер ADO.NET для SQL Server.

Основний тип `SqlConnectionStringBuilder`.

<a name="entry-csharp-using-system-data-sqlclient-коли-використовувати"></a>
### Коли використовувати

Супровід проєкту на System.Data.SqlClient. Побудовник допомагає перевірити назви параметрів провайдера.

<a name="entry-csharp-using-system-data-sqlclient-підключення-в-рушії"></a>
### Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.Data.SqlClient;`
- Збірки `System.Data.SqlClient.dll`
- Збірка перенаправляє типи до іншої DLL `System.Data.SqlClient.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-data-sqlclient-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.Data.SqlClient;

System.Console.WriteLine(typeof(SqlConnectionStringBuilder).Name);
```

<a name="entry-csharp-using-system-data-sqlclient-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Data.SqlClient;

var profile = new SqlConnectionStringBuilder { InitialCatalog = "Inventory", ConnectTimeout = 5 };
Console.WriteLine(profile.ConnectTimeout);
```

<a name="entry-csharp-using-system-data-sqlclient-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Data.SqlClient](https://learn.microsoft.com/dotnet/api/system.data.sqlclient?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sqlclient?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-data-sqltypes"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sqltypes) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sqltypes) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes)

<a name="entry-csharp-using-system-data-sqltypes-using-systemdatasqltypes"></a>
## `using System.Data.SqlTypes;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-data-sqltypes-призначення"></a>
### Призначення

Прості типи за правилами SQL, зокрема цілі й дробові числа з NULL.

Основний тип `SqlInt32`.

<a name="entry-csharp-using-system-data-sqltypes-коли-використовувати"></a>
### Коли використовувати

Розрізнення SQL NULL і нуля під час обробки значення з бази.

<a name="entry-csharp-using-system-data-sqltypes-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Data.SqlTypes;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Data.Common.dll`
- Збірка перенаправляє типи до іншої DLL `System.Data.Common.dll`, `System.Data.SqlClient.dll`

<a name="entry-csharp-using-system-data-sqltypes-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Data.SqlTypes;

System.Console.WriteLine(typeof(SqlInt32).Name);
```

<a name="entry-csharp-using-system-data-sqltypes-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Data.SqlTypes;

SqlInt32 quantity = SqlInt32.Null;
Console.WriteLine(quantity.IsNull ? "Missing" : quantity.Value.ToString());
```

<a name="entry-csharp-using-system-data-sqltypes-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Data.SqlTypes](https://learn.microsoft.com/dotnet/api/system.data.sqltypes?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sqltypes?view=net-10.0`


<a name="entry-csharp-using-system-data"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-data) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-data) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data)

<a name="entry-csharp-using-system-data-using-systemdata"></a>
## `using System.Data;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-data-призначення"></a>
### Призначення

Таблиці й набори даних у пам’яті, переліки для роботи з даними.

Основний тип `DataTable`.

<a name="entry-csharp-using-system-data-коли-використовувати"></a>
### Коли використовувати

Збирання табличних результатів перед створенням звіту або експортом.

<a name="entry-csharp-using-system-data-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Data;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Data.Common.dll`
- Збірка перенаправляє типи до іншої DLL `System.Data.Common.dll`, `System.Data.SqlClient.dll`

<a name="entry-csharp-using-system-data-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Data;

System.Console.WriteLine(typeof(DataTable).Name);
```

<a name="entry-csharp-using-system-data-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Data;

using var table = new DataTable("Loot");
table.Columns.Add("Quantity", typeof(int));
table.Rows.Add(42);
Console.WriteLine(table.Rows.Count);
```

<a name="entry-csharp-using-system-data-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Data](https://learn.microsoft.com/dotnet/api/system.data?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-codeanalysis"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-codeanalysis) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-codeanalysis) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis)

<a name="entry-csharp-using-system-diagnostics-codeanalysis-using-systemdiagnosticscodeanalysis"></a>
## `using System.Diagnostics.CodeAnalysis;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-codeanalysis-призначення"></a>
### Призначення

Атрибути підказок для аналізу null та інших правил компілятора.

Основний тип `NotNullWhenAttribute`.

<a name="entry-csharp-using-system-diagnostics-codeanalysis-коли-використовувати"></a>
### Коли використовувати

Опис гарантії виходу методу Try: значення наявне за результату true.

<a name="entry-csharp-using-system-diagnostics-codeanalysis-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Diagnostics.CodeAnalysis;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-diagnostics-codeanalysis-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Diagnostics.CodeAnalysis;

System.Console.WriteLine(typeof(NotNullWhenAttribute).Name);
```

<a name="entry-csharp-using-system-diagnostics-codeanalysis-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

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

<a name="entry-csharp-using-system-diagnostics-codeanalysis-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Diagnostics.CodeAnalysis](https://learn.microsoft.com/dotnet/api/system.diagnostics.codeanalysis?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-contracts"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-contracts) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-contracts) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts)

<a name="entry-csharp-using-system-diagnostics-contracts-using-systemdiagnosticscontracts"></a>
## `using System.Diagnostics.Contracts;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-contracts-призначення"></a>
### Призначення

Атрибути й категорії помилок колишнього Code Contracts.

Основний тип `ContractFailureKind`.

<a name="entry-csharp-using-system-diagnostics-contracts-коли-використовувати"></a>
### Коли використовувати

Розбір повідомлень старого коду про передумови, післяумови та інваріанти.

<a name="entry-csharp-using-system-diagnostics-contracts-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Diagnostics.Contracts;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Diagnostics.Contracts.dll`, `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-diagnostics-contracts-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Diagnostics.Contracts;

System.Console.WriteLine(typeof(ContractFailureKind).Name);
```

<a name="entry-csharp-using-system-diagnostics-contracts-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Diagnostics.Contracts;

ContractFailureKind failure = ContractFailureKind.Precondition;
Console.WriteLine(failure);
```

<a name="entry-csharp-using-system-diagnostics-contracts-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Diagnostics.Contracts](https://learn.microsoft.com/dotnet/api/system.diagnostics.contracts?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.contracts?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-eventing-reader"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-eventing-reader) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-eventing-reader) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader)

<a name="entry-csharp-using-system-diagnostics-eventing-reader-using-systemdiagnosticseventingreader"></a>
## `using System.Diagnostics.Eventing.Reader;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-eventing-reader-призначення"></a>
### Призначення

Читачі, запити й метадані журналів подій Windows.

Основний тип `PathType`.

<a name="entry-csharp-using-system-diagnostics-eventing-reader-коли-використовувати"></a>
### Коли використовувати

Вибір між файлом та іменованим журналом для діагностичного запиту. Для читання потрібні Windows і бібліотека EventLog.

<a name="entry-csharp-using-system-diagnostics-eventing-reader-підключення-в-рушії"></a>
### Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.Diagnostics.Eventing.Reader;`
- Збірки `System.Diagnostics.EventLog.dll`
- Збірка перенаправляє типи до іншої DLL `System.Diagnostics.EventLog.dll`

<a name="entry-csharp-using-system-diagnostics-eventing-reader-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.Diagnostics.Eventing.Reader;

System.Console.WriteLine(typeof(PathType).Name);
```

<a name="entry-csharp-using-system-diagnostics-eventing-reader-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Diagnostics.Eventing.Reader;

if (OperatingSystem.IsWindows())
{
    PathType location = PathType.FilePath;
    Console.WriteLine(location);
}
```

<a name="entry-csharp-using-system-diagnostics-eventing-reader-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Diagnostics.Eventing.Reader](https://learn.microsoft.com/dotnet/api/system.diagnostics.eventing.reader?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.eventing.reader?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-diagnostics-metrics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-metrics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-metrics) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics)

<a name="entry-csharp-using-system-diagnostics-metrics-using-systemdiagnosticsmetrics"></a>
## `using System.Diagnostics.Metrics;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-metrics-призначення"></a>
### Призначення

Лічильники, гістограми й спостережувані вимірювання.

Основний тип `Meter`.

<a name="entry-csharp-using-system-diagnostics-metrics-коли-використовувати"></a>
### Коли використовувати

Реєстрація завершених операцій для вже налаштованого слухача метрик.

<a name="entry-csharp-using-system-diagnostics-metrics-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Diagnostics.Metrics;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Diagnostics.DiagnosticSource.dll`

<a name="entry-csharp-using-system-diagnostics-metrics-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Diagnostics.Metrics;

System.Console.WriteLine(typeof(Meter).Name);
```

<a name="entry-csharp-using-system-diagnostics-metrics-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Diagnostics.Metrics;

using var meter = new Meter("Example.Inventory", "1.0");
var counter = meter.CreateCounter<int>("inventory.checked");
counter.Add(1);
Console.WriteLine(counter.Name);
```

<a name="entry-csharp-using-system-diagnostics-metrics-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Diagnostics.Metrics](https://learn.microsoft.com/dotnet/api/system.diagnostics.metrics?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.metrics?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-performancedata"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-performancedata) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-performancedata) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-performancedata) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata)

<a name="entry-csharp-using-system-diagnostics-performancedata-using-systemdiagnosticsperformancedata"></a>
## `using System.Diagnostics.PerformanceData;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-performancedata-призначення"></a>
### Призначення

Набори й типи даних показників продуктивності Windows.

Основний тип `CounterSetInstanceType`.

<a name="entry-csharp-using-system-diagnostics-performancedata-коли-використовувати"></a>
### Коли використовувати

Вибір режиму екземплярів лічильників у діагностичному постачальнику Windows. Приклад використовує лише метадані.

<a name="entry-csharp-using-system-diagnostics-performancedata-підключення-в-рушії"></a>
### Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.Diagnostics.PerformanceData;`
- Збірки `System.Diagnostics.PerformanceCounter.dll`
- Збірка перенаправляє типи до іншої DLL `System.Diagnostics.PerformanceCounter.dll`

<a name="entry-csharp-using-system-diagnostics-performancedata-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.Diagnostics.PerformanceData;

System.Console.WriteLine(typeof(CounterSetInstanceType).Name);
```

<a name="entry-csharp-using-system-diagnostics-performancedata-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Diagnostics.PerformanceData;

Console.WriteLine(string.Join(", ", Enum.GetNames<CounterSetInstanceType>()));
```

<a name="entry-csharp-using-system-diagnostics-performancedata-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Diagnostics.PerformanceData](https://learn.microsoft.com/dotnet/api/system.diagnostics.performancedata?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.performancedata?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-diagnostics-symbolstore"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-symbolstore) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-symbolstore) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-symbolstore) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore)

<a name="entry-csharp-using-system-diagnostics-symbolstore-using-systemdiagnosticssymbolstore"></a>
## `using System.Diagnostics.SymbolStore;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-symbolstore-призначення"></a>
### Призначення

Контракти й токени сховищ символів зневадження.

Основний тип `SymbolToken`.

<a name="entry-csharp-using-system-diagnostics-symbolstore-коли-використовувати"></a>
### Коли використовувати

Передавання або відображення токена метаданих в інструментах обробки символів зневадження.

<a name="entry-csharp-using-system-diagnostics-symbolstore-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Diagnostics.SymbolStore;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Diagnostics.StackTrace.dll`, `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Diagnostics.StackTrace.dll`, `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-diagnostics-symbolstore-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Diagnostics.SymbolStore;

System.Console.WriteLine(typeof(SymbolToken).Name);
```

<a name="entry-csharp-using-system-diagnostics-symbolstore-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Diagnostics.SymbolStore;

var token = new SymbolToken(0x06000001);
Console.WriteLine($"0x{token.GetToken():X8}");
```

<a name="entry-csharp-using-system-diagnostics-symbolstore-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Diagnostics.SymbolStore](https://learn.microsoft.com/dotnet/api/system.diagnostics.symbolstore?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.symbolstore?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-tracing"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-tracing) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-tracing) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-tracing) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing)

<a name="entry-csharp-using-system-diagnostics-tracing-using-systemdiagnosticstracing"></a>
## `using System.Diagnostics.Tracing;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-tracing-призначення"></a>
### Призначення

Публікація структурованих подій, слухачі й дані подій.

Основний тип `EventSource`.

<a name="entry-csharp-using-system-diagnostics-tracing-коли-використовувати"></a>
### Коли використовувати

Надсилання іменованої події в інструмент діагностики за наявності активного слухача.

<a name="entry-csharp-using-system-diagnostics-tracing-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Diagnostics.Tracing;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Diagnostics.Tracing.dll`, `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-diagnostics-tracing-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Diagnostics.Tracing;

System.Console.WriteLine(typeof(EventSource).Name);
```

<a name="entry-csharp-using-system-diagnostics-tracing-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Diagnostics.Tracing;

using var trace = new EventSource("Example-Inventory");
if (trace.IsEnabled()) trace.Write("Refresh", new { Count = 42 });
Console.WriteLine(trace.Name);
```

<a name="entry-csharp-using-system-diagnostics-tracing-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Diagnostics.Tracing](https://learn.microsoft.com/dotnet/api/system.diagnostics.tracing?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.tracing?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics)

<a name="entry-csharp-using-system-diagnostics-using-systemdiagnostics"></a>
## `using System.Diagnostics;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-призначення"></a>
### Призначення

Вимірювання часу, зневадження, трасування й робота з процесами.

Основний тип `Stopwatch`.

<a name="entry-csharp-using-system-diagnostics-коли-використовувати"></a>
### Коли використовувати

Вимірювання тривалості операції монотонним секундоміром.

<a name="entry-csharp-using-system-diagnostics-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Diagnostics;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Diagnostics.DiagnosticSource.dll`, `System.Diagnostics.FileVersionInfo.dll`, `System.Diagnostics.Process.dll`, `System.Diagnostics.TextWriterTraceListener.dll`, `System.Diagnostics.TraceSource.dll`, `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Diagnostics.EventLog.dll`, `System.Diagnostics.FileVersionInfo.dll`, `System.Diagnostics.PerformanceCounter.dll`, `System.Diagnostics.Process.dll`, `System.Diagnostics.StackTrace.dll`, `System.Diagnostics.TextWriterTraceListener.dll`, `System.Diagnostics.TraceSource.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-diagnostics-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Diagnostics;

System.Console.WriteLine(typeof(Stopwatch).Name);
```

<a name="entry-csharp-using-system-diagnostics-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Diagnostics;

var stopwatch = Stopwatch.StartNew();
int squared = 42 * 42;
stopwatch.Stop();
Console.WriteLine($"{squared}: {stopwatch.Elapsed.TotalMilliseconds:F3} ms");
```

<a name="entry-csharp-using-system-diagnostics-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Diagnostics](https://learn.microsoft.com/dotnet/api/system.diagnostics?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics?view=net-10.0`


<a name="entry-csharp-using-system-drawing-configuration"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-configuration) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-configuration) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-configuration) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-configuration) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration)

<a name="entry-csharp-using-system-drawing-configuration-using-systemdrawingconfiguration"></a>
## `using System.Drawing.Configuration;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-configuration-призначення"></a>
### Призначення

Метадані старої конфігурації System.Drawing.

Основний тип `SystemDrawingSection`.

<a name="entry-csharp-using-system-drawing-configuration-коли-використовувати"></a>
### Коли використовувати

Пошук параметрів графіки під час перенесення застосунку .NET Framework. Перевірте посилання для цільової платформи.

<a name="entry-csharp-using-system-drawing-configuration-підключення-в-рушії"></a>
### Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.Drawing.Configuration;`
- Збірки `System.Configuration.ConfigurationManager.dll`
- Збірка перенаправляє типи до іншої DLL `System.Configuration.ConfigurationManager.dll`

<a name="entry-csharp-using-system-drawing-configuration-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.Drawing.Configuration;

System.Console.WriteLine(typeof(SystemDrawingSection).Name);
```

<a name="entry-csharp-using-system-drawing-configuration-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Drawing.Configuration;

Console.WriteLine(typeof(SystemDrawingSection).FullName);
```

<a name="entry-csharp-using-system-drawing-configuration-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Drawing.Configuration](https://learn.microsoft.com/dotnet/api/system.drawing.configuration?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.configuration?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing-design"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-design) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-design) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-design) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-design) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design)

<a name="entry-csharp-using-system-drawing-design-using-systemdrawingdesign"></a>
## `using System.Drawing.Design;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-design-призначення"></a>
### Призначення

Типи редакторів властивостей і категорій інструментів для дизайнерів графіки.

Основний тип `CategoryNameCollection`.

<a name="entry-csharp-using-system-drawing-design-коли-використовувати"></a>
### Коли використовувати

Перевірка типу категорії під час супроводу компонувальника інтерфейсу Windows.

<a name="entry-csharp-using-system-drawing-design-підключення-в-рушії"></a>
### Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.Drawing.Design;`
- Збірки `System.Drawing.Common.dll`
- Збірка перенаправляє типи до іншої DLL `System.Drawing.Common.dll`

<a name="entry-csharp-using-system-drawing-design-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.Drawing.Design;

System.Console.WriteLine(typeof(CategoryNameCollection).Name);
```

<a name="entry-csharp-using-system-drawing-design-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Drawing.Design;

Console.WriteLine(typeof(CategoryNameCollection).Assembly.GetName().Name);
```

<a name="entry-csharp-using-system-drawing-design-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Drawing.Design](https://learn.microsoft.com/dotnet/api/system.drawing.design?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.design?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing-drawing2d"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-drawing2d) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-drawing2d) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d)

<a name="entry-csharp-using-system-drawing-drawing2d-using-systemdrawingdrawing2d"></a>
## `using System.Drawing.Drawing2D;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-drawing2d-призначення"></a>
### Призначення

Контури, перетворення й параметри двовимірного рендера Windows GDI+.

Основний тип `SmoothingMode`.

<a name="entry-csharp-using-system-drawing-drawing2d-коли-використовувати"></a>
### Коли використовувати

Вибір згладжування перед малюванням фігур у застосунку з System.Drawing.Common.

<a name="entry-csharp-using-system-drawing-drawing2d-підключення-в-рушії"></a>
### Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.Drawing.Drawing2D;`
- Збірки `System.Drawing.Common.dll`
- Збірка перенаправляє типи до іншої DLL `System.Drawing.Common.dll`

<a name="entry-csharp-using-system-drawing-drawing2d-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.Drawing.Drawing2D;

System.Console.WriteLine(typeof(SmoothingMode).Name);
```

<a name="entry-csharp-using-system-drawing-drawing2d-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Drawing.Drawing2D;

SmoothingMode smoothing = SmoothingMode.AntiAlias;
Console.WriteLine(smoothing);
```

<a name="entry-csharp-using-system-drawing-drawing2d-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Drawing.Drawing2D](https://learn.microsoft.com/dotnet/api/system.drawing.drawing2d?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.drawing2d?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing-imaging"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-imaging) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging)

<a name="entry-csharp-using-system-drawing-imaging-using-systemdrawingimaging"></a>
## `using System.Drawing.Imaging;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-imaging-призначення"></a>
### Призначення

Формати пікселів, кодеки зображень і типи перетворень.

Основний тип `PixelFormat`.

<a name="entry-csharp-using-system-drawing-imaging-коли-використовувати"></a>
### Коли використовувати

Вибір формату зображення з окремими каналами прозорості, червоного, зеленого й синього.

<a name="entry-csharp-using-system-drawing-imaging-підключення-в-рушії"></a>
### Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.Drawing.Imaging;`
- Збірки `System.Drawing.Common.dll`
- Збірка перенаправляє типи до іншої DLL `System.Drawing.Common.dll`

<a name="entry-csharp-using-system-drawing-imaging-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.Drawing.Imaging;

System.Console.WriteLine(typeof(PixelFormat).Name);
```

<a name="entry-csharp-using-system-drawing-imaging-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Drawing.Imaging;

PixelFormat format = PixelFormat.Format32bppArgb;
Console.WriteLine(format);
```

<a name="entry-csharp-using-system-drawing-imaging-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Drawing.Imaging](https://learn.microsoft.com/dotnet/api/system.drawing.imaging?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.imaging?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing-printing"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-printing) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing)

<a name="entry-csharp-using-system-drawing-printing-using-systemdrawingprinting"></a>
## `using System.Drawing.Printing;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-printing-призначення"></a>
### Призначення

Параметри сторінки, принтера й завдання друку Windows.

Основний тип `Duplex`.

<a name="entry-csharp-using-system-drawing-printing-коли-використовувати"></a>
### Коли використовувати

Вибір одностороннього друку чи напрямку перевертання до звернення до принтера.

<a name="entry-csharp-using-system-drawing-printing-підключення-в-рушії"></a>
### Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.Drawing.Printing;`
- Збірки `System.Drawing.Common.dll`
- Збірка перенаправляє типи до іншої DLL `System.Drawing.Common.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-drawing-printing-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.Drawing.Printing;

System.Console.WriteLine(typeof(Duplex).Name);
```

<a name="entry-csharp-using-system-drawing-printing-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Drawing.Printing;

Duplex mode = Duplex.Simplex;
Console.WriteLine(mode);
```

<a name="entry-csharp-using-system-drawing-printing-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Drawing.Printing](https://learn.microsoft.com/dotnet/api/system.drawing.printing?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.printing?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing-text"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-text) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text)

<a name="entry-csharp-using-system-drawing-text-using-systemdrawingtext"></a>
## `using System.Drawing.Text;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-text-призначення"></a>
### Призначення

Налаштування малювання тексту GDI+ й колекції шрифтів.

Основний тип `TextRenderingHint`.

<a name="entry-csharp-using-system-drawing-text-коли-використовувати"></a>
### Коли використовувати

Вибір згладжування підпису в графічному застосунку Windows.

<a name="entry-csharp-using-system-drawing-text-підключення-в-рушії"></a>
### Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.Drawing.Text;`
- Збірки `System.Drawing.Common.dll`
- Збірка перенаправляє типи до іншої DLL `System.Drawing.Common.dll`

<a name="entry-csharp-using-system-drawing-text-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.Drawing.Text;

System.Console.WriteLine(typeof(TextRenderingHint).Name);
```

<a name="entry-csharp-using-system-drawing-text-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Drawing.Text;

TextRenderingHint style = TextRenderingHint.AntiAliasGridFit;
Console.WriteLine(style);
```

<a name="entry-csharp-using-system-drawing-text-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Drawing.Text](https://learn.microsoft.com/dotnet/api/system.drawing.text?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.text?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing)

<a name="entry-csharp-using-system-drawing-using-systemdrawing"></a>
## `using System.Drawing;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-призначення"></a>
### Призначення

Двовимірна геометрія й колір. У прикладі використано переносимі примітиви.

Основний тип `Rectangle`.

<a name="entry-csharp-using-system-drawing-коли-використовувати"></a>
### Коли використовувати

Перевірка входження точки до прямокутника інтерфейсу перед малюванням або обробкою введення.

<a name="entry-csharp-using-system-drawing-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Drawing;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.ComponentModel.TypeConverter.dll`, `System.Drawing.Primitives.dll`
- Збірка перенаправляє типи до іншої DLL `System.ComponentModel.TypeConverter.dll`, `System.Drawing.Common.dll`, `System.Drawing.Primitives.dll`

<a name="entry-csharp-using-system-drawing-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Drawing;

System.Console.WriteLine(typeof(Rectangle).Name);
```

<a name="entry-csharp-using-system-drawing-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Drawing;

var journal = new Rectangle(10, 20, 180, 60);
Console.WriteLine(journal.Contains(new Point(30, 35)));
```

<a name="entry-csharp-using-system-drawing-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Drawing](https://learn.microsoft.com/dotnet/api/system.drawing?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing?view=net-10.0`


<a name="entry-csharp-using-system-dynamic"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic)

<a name="entry-csharp-using-system-dynamic-using-systemdynamic"></a>
## `using System.Dynamic;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-dynamic-призначення"></a>
### Призначення

Абстракції динамічного зв’язування й об’єкти з доповнюваними властивостями.

Основний тип `ExpandoObject`.

<a name="entry-csharp-using-system-dynamic-коли-використовувати"></a>
### Коли використовувати

Створення тимчасового об’єкта, поля якого адаптер додає під час виконання.

<a name="entry-csharp-using-system-dynamic-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Dynamic;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Linq.Expressions.dll`
- Збірка перенаправляє типи до іншої DLL `System.Linq.Expressions.dll`

<a name="entry-csharp-using-system-dynamic-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Dynamic;

System.Console.WriteLine(typeof(ExpandoObject).Name);
```

<a name="entry-csharp-using-system-dynamic-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Dynamic;

dynamic row = new ExpandoObject();
row.Quantity = 42;
Console.WriteLine(row.Quantity);
```

<a name="entry-csharp-using-system-dynamic-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Dynamic](https://learn.microsoft.com/dotnet/api/system.dynamic?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.dynamic?view=net-10.0`


<a name="entry-csharp-using-system-formats-asn1"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1)

<a name="entry-csharp-using-system-formats-asn1-using-systemformatsasn1"></a>
## `using System.Formats.Asn1;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-formats-asn1-призначення"></a>
### Призначення

Двійкове читання й запис ASN.1 у форматах BER, CER і DER.

Основний тип `AsnReader`.

<a name="entry-csharp-using-system-formats-asn1-коли-використовувати"></a>
### Коли використовувати

Читання поля DER цілого типу з локального тестового буфера або сертифіката.

<a name="entry-csharp-using-system-formats-asn1-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Formats.Asn1;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Formats.Asn1.dll`

<a name="entry-csharp-using-system-formats-asn1-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Formats.Asn1;

System.Console.WriteLine(typeof(AsnReader).Name);
```

<a name="entry-csharp-using-system-formats-asn1-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Formats.Asn1;

var reader = new AsnReader(new byte[] { 0x02, 0x01, 0x2A }, AsnEncodingRules.DER);
Console.WriteLine(reader.ReadInteger());
```

<a name="entry-csharp-using-system-formats-asn1-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Formats.Asn1](https://learn.microsoft.com/dotnet/api/system.formats.asn1?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.formats.asn1?view=net-10.0`


<a name="entry-csharp-using-system-formats-tar"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar)

<a name="entry-csharp-using-system-formats-tar-using-systemformatstar"></a>
## `using System.Formats.Tar;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-formats-tar-призначення"></a>
### Призначення

Читання й запис заголовків і вмісту архівів TAR.

Основний тип `TarWriter`.

<a name="entry-csharp-using-system-formats-tar-коли-використовувати"></a>
### Коли використовувати

Створення невеликого архіву в пам’яті перед передаванням у сховище.

<a name="entry-csharp-using-system-formats-tar-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Formats.Tar;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Formats.Tar.dll`

<a name="entry-csharp-using-system-formats-tar-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Formats.Tar;

System.Console.WriteLine(typeof(TarWriter).Name);
```

<a name="entry-csharp-using-system-formats-tar-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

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

<a name="entry-csharp-using-system-formats-tar-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Formats.Tar](https://learn.microsoft.com/dotnet/api/system.formats.tar?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.formats.tar?view=net-10.0`


<a name="entry-csharp-using-system-io-compression"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression)

<a name="entry-csharp-using-system-io-compression-using-systemiocompression"></a>
## `using System.IO.Compression;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-io-compression-призначення"></a>
### Призначення

Стиснення потоків і робота із ZIP.

Основний тип `ZipArchive`.

<a name="entry-csharp-using-system-io-compression-коли-використовувати"></a>
### Коли використовувати

Коли кілька файлів треба передати як один ZIP, створіть іменовані записи через `ZipArchive.CreateEntry` і закрийте архів, щоб завершити запис.

<a name="entry-csharp-using-system-io-compression-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.IO.Compression;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.IO.Compression.Brotli.dll`, `System.IO.Compression.ZipFile.dll`, `System.IO.Compression.dll`
- Збірка перенаправляє типи до іншої DLL `System.IO.Compression.Brotli.dll`, `System.IO.Compression.ZipFile.dll`, `System.IO.Compression.dll`

<a name="entry-csharp-using-system-io-compression-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.IO.Compression;

System.Console.WriteLine(typeof(ZipArchive).Name);
```

<a name="entry-csharp-using-system-io-compression-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.IO.Compression;
using System;

using var memory = new System.IO.MemoryStream();
using var zip = new ZipArchive(memory, ZipArchiveMode.Create);
Console.WriteLine(zip.CreateEntry("notes.txt").Name);
```

<a name="entry-csharp-using-system-io-compression-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.IO.Compression](https://learn.microsoft.com/dotnet/api/system.io.compression?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-enumeration"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration)

<a name="entry-csharp-using-system-io-enumeration-using-systemioenumeration"></a>
## `using System.IO.Enumeration;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-io-enumeration-призначення"></a>
### Призначення

Фільтрація імен та налаштування обходу каталогів.

Основний тип `FileSystemName`.

<a name="entry-csharp-using-system-io-enumeration-коли-використовувати"></a>
### Коли використовувати

Щоб відібрати імена скриптів із суфіксом `.csx` під час обходу каталогу, перевіряйте ім’я через `FileSystemName.MatchesSimpleExpression` і задавайте чутливість до регістру за правилами проєкту.

<a name="entry-csharp-using-system-io-enumeration-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.IO.Enumeration;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-io-enumeration-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.IO.Enumeration;

System.Console.WriteLine(typeof(FileSystemName).Name);
```

<a name="entry-csharp-using-system-io-enumeration-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.IO.Enumeration;
using System;

Console.WriteLine(FileSystemName.MatchesSimpleExpression("*.csx", "demo.csx"));
```

<a name="entry-csharp-using-system-io-enumeration-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.IO.Enumeration](https://learn.microsoft.com/dotnet/api/system.io.enumeration?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-isolatedstorage"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage)

<a name="entry-csharp-using-system-io-isolatedstorage-using-systemioisolatedstorage"></a>
## `using System.IO.IsolatedStorage;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-io-isolatedstorage-призначення"></a>
### Призначення

Сховище файлів з областю ізоляції застосунку.

Основний тип `IsolatedStorageFile`.

<a name="entry-csharp-using-system-io-isolatedstorage-коли-використовувати"></a>
### Коли використовувати

У коді сумісності налаштуйте `IsolatedStorageScope`, коли потрібно окреме файлове сховище для кожного користувача або збірки.

<a name="entry-csharp-using-system-io-isolatedstorage-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.IO.IsolatedStorage;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.IO.IsolatedStorage.dll`
- Збірка перенаправляє типи до іншої DLL `System.IO.IsolatedStorage.dll`

<a name="entry-csharp-using-system-io-isolatedstorage-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.IO.IsolatedStorage;

System.Console.WriteLine(typeof(IsolatedStorageFile).Name);
```

<a name="entry-csharp-using-system-io-isolatedstorage-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.IO.IsolatedStorage;
using System;

var scope = IsolatedStorageScope.User | IsolatedStorageScope.Assembly;
Console.WriteLine(scope.HasFlag(IsolatedStorageScope.User));
```

<a name="entry-csharp-using-system-io-isolatedstorage-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.IO.IsolatedStorage](https://learn.microsoft.com/dotnet/api/system.io.isolatedstorage?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-memorymappedfiles"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles)

<a name="entry-csharp-using-system-io-memorymappedfiles-using-systemiomemorymappedfiles"></a>
## `using System.IO.MemoryMappedFiles;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-io-memorymappedfiles-призначення"></a>
### Призначення

Відображення ділянок файлу в пам’ять для доступу за зміщенням.

Основний тип `MemoryMappedFile`.

<a name="entry-csharp-using-system-io-memorymappedfiles-коли-використовувати"></a>
### Коли використовувати

Для повторного читання полів бінарного файлу за відомими зміщеннями створіть представлення карти пам’яті та перевіряйте межі перед операцією.

<a name="entry-csharp-using-system-io-memorymappedfiles-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.IO.MemoryMappedFiles;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.IO.MemoryMappedFiles.dll`
- Збірка перенаправляє типи до іншої DLL `System.IO.MemoryMappedFiles.dll`

<a name="entry-csharp-using-system-io-memorymappedfiles-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.IO.MemoryMappedFiles;

System.Console.WriteLine(typeof(MemoryMappedFile).Name);
```

<a name="entry-csharp-using-system-io-memorymappedfiles-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.IO.MemoryMappedFiles;
using System;

using var map = MemoryMappedFile.CreateNew(null, 64);
using var view = map.CreateViewAccessor();
view.Write(0, 42);
Console.WriteLine(view.ReadInt32(0));
```

<a name="entry-csharp-using-system-io-memorymappedfiles-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.IO.MemoryMappedFiles](https://learn.microsoft.com/dotnet/api/system.io.memorymappedfiles?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-packaging"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging)

<a name="entry-csharp-using-system-io-packaging-using-systemiopackaging"></a>
## `using System.IO.Packaging;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-io-packaging-призначення"></a>
### Призначення

Контейнери з частин і зв’язків, наприклад документи Open XML.

Основний тип `Package`.

<a name="entry-csharp-using-system-io-packaging-коли-використовувати"></a>
### Коли використовувати

Використовуйте `Package`, коли документ Open XML складається з окремих частин і потрібно знайти або додати зв’язки між ними.

<a name="entry-csharp-using-system-io-packaging-підключення-в-рушії"></a>
### Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.IO.Packaging;`
- Збірки `System.IO.Packaging.dll`
- Збірка перенаправляє типи до іншої DLL `System.IO.Packaging.dll`

<a name="entry-csharp-using-system-io-packaging-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.IO.Packaging;

System.Console.WriteLine(typeof(Package).Name);
```

<a name="entry-csharp-using-system-io-packaging-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.IO.Packaging;
using System;
using System.Linq;

using var contents = new System.IO.MemoryStream();
using var package = Package.Open(contents, System.IO.FileMode.Create);
Console.WriteLine(package.GetParts().Count());
```

<a name="entry-csharp-using-system-io-packaging-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.IO.Packaging](https://learn.microsoft.com/dotnet/api/system.io.packaging?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-pipelines"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines)

<a name="entry-csharp-using-system-io-pipelines-using-systemiopipelines"></a>
## `using System.IO.Pipelines;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-io-pipelines-призначення"></a>
### Призначення

Буферизована передача байтів між виробником і споживачем.

Основний тип `Pipe`.

<a name="entry-csharp-using-system-io-pipelines-коли-використовувати"></a>
### Коли використовувати

Використовуйте `Pipe`, коли один компонент подає порції байтів, а інший обробляє їх поступово. Після читання позначайте вже спожиту ділянку через `AdvanceTo`.

<a name="entry-csharp-using-system-io-pipelines-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.IO.Pipelines;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.IO.Pipelines.dll`

<a name="entry-csharp-using-system-io-pipelines-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.IO.Pipelines;

System.Console.WriteLine(typeof(Pipe).Name);
```

<a name="entry-csharp-using-system-io-pipelines-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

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

<a name="entry-csharp-using-system-io-pipelines-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.IO.Pipelines](https://learn.microsoft.com/dotnet/api/system.io.pipelines?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-pipes"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes)

<a name="entry-csharp-using-system-io-pipes-using-systemiopipes"></a>
## `using System.IO.Pipes;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-io-pipes-призначення"></a>
### Призначення

Іменовані й анонімні канали для зв’язку процесів.

Основний тип `NamedPipeClientStream`.

<a name="entry-csharp-using-system-io-pipes-коли-використовувати"></a>
### Коли використовувати

Використовуйте `NamedPipeClientStream`, коли клієнтському процесу треба під’єднатися до локальної служби за погодженим ім’ям каналу.

<a name="entry-csharp-using-system-io-pipes-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.IO.Pipes;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.IO.Pipes.dll`
- Збірка перенаправляє типи до іншої DLL `System.IO.Pipes.AccessControl.dll`, `System.IO.Pipes.dll`

<a name="entry-csharp-using-system-io-pipes-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.IO.Pipes;

System.Console.WriteLine(typeof(NamedPipeClientStream).Name);
```

<a name="entry-csharp-using-system-io-pipes-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.IO.Pipes;
using System;

using var connection = new NamedPipeClientStream(".", "example-pipe");
Console.WriteLine(connection.IsConnected);
```

<a name="entry-csharp-using-system-io-pipes-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.IO.Pipes](https://learn.microsoft.com/dotnet/api/system.io.pipes?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-ports"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports)

<a name="entry-csharp-using-system-io-ports-using-systemioports"></a>
## `using System.IO.Ports;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-io-ports-призначення"></a>
### Призначення

Налаштування доступу до послідовних COM-пристроїв.

Основний тип `SerialPort`.

<a name="entry-csharp-using-system-io-ports-коли-використовувати"></a>
### Коли використовувати

Створіть `SerialPort` для локального послідовного пристрою і встановіть швидкість, парність та інші параметри відповідно до його документації перед відкриттям порту.

<a name="entry-csharp-using-system-io-ports-підключення-в-рушії"></a>
### Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.IO.Ports;`
- Збірки `System.IO.Ports.dll`
- Збірка перенаправляє типи до іншої DLL `System.IO.Ports.dll`

<a name="entry-csharp-using-system-io-ports-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.IO.Ports;

System.Console.WriteLine(typeof(SerialPort).Name);
```

<a name="entry-csharp-using-system-io-ports-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.IO.Ports;
using System;

using var port = new SerialPort("COM1", 9600);
Console.WriteLine(port.BaudRate);
```

<a name="entry-csharp-using-system-io-ports-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.IO.Ports](https://learn.microsoft.com/dotnet/api/system.io.ports?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-linq-expressions-interpreter"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter)

<a name="entry-csharp-using-system-linq-expressions-interpreter-using-systemlinqexpressionsinterpreter"></a>
## `using System.Linq.Expressions.Interpreter;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-linq-expressions-interpreter-призначення"></a>
### Призначення

Інфраструктура інтерпретатора дерев виразів.

Основний тип `LightLambda`.

<a name="entry-csharp-using-system-linq-expressions-interpreter-коли-використовувати"></a>
### Коли використовувати

Коли середовище обмежує генерацію коду, запускайте сумісне дерево через `Compile(preferInterpretation: true)` і перевіряйте поведінку на цільовому рантаймі.

<a name="entry-csharp-using-system-linq-expressions-interpreter-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Linq.Expressions.Interpreter;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Linq.Expressions.dll`

<a name="entry-csharp-using-system-linq-expressions-interpreter-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Linq.Expressions.Interpreter;

System.Console.WriteLine(typeof(LightLambda).Name);
```

<a name="entry-csharp-using-system-linq-expressions-interpreter-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Linq.Expressions.Interpreter;
using System;

System.Linq.Expressions.Expression<Func<int>> expr = () => 6 * 7;
Console.WriteLine(expr.Compile(preferInterpretation: true)());
```

<a name="entry-csharp-using-system-linq-expressions-interpreter-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Linq.Expressions.Interpreter](https://learn.microsoft.com/dotnet/api/system.linq.expressions.interpreter?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-linq-expressions"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions)

<a name="entry-csharp-using-system-linq-expressions-using-systemlinqexpressions"></a>
## `using System.Linq.Expressions;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-linq-expressions-призначення"></a>
### Призначення

Дерева виразів для запитів і складених правил.

Основний тип `Expression`.

<a name="entry-csharp-using-system-linq-expressions-коли-використовувати"></a>
### Коли використовувати

Зберігайте умову як `Expression<Func<…>>`, якщо її має переглянути конструктор запитів або якщо правило треба сформувати перед компіляцією делегата.

<a name="entry-csharp-using-system-linq-expressions-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Linq.Expressions;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Linq.Expressions.dll`
- Збірка перенаправляє типи до іншої DLL `System.Linq.Expressions.dll`

<a name="entry-csharp-using-system-linq-expressions-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Linq.Expressions;

System.Console.WriteLine(typeof(Expression).Name);
```

<a name="entry-csharp-using-system-linq-expressions-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Linq.Expressions;
using System;

Expression<Func<int, bool>> isHealthy = hp => hp >= 40;
Console.WriteLine(isHealthy.Compile()(55));
```

<a name="entry-csharp-using-system-linq-expressions-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Linq.Expressions](https://learn.microsoft.com/dotnet/api/system.linq.expressions?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-media"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-media)

<a name="entry-csharp-using-system-media-using-systemmedia"></a>
## `using System.Media;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-media-призначення"></a>
### Призначення

Сигнали Windows і відтворення WAV.

Основний тип `SoundPlayer`.

<a name="entry-csharp-using-system-media-коли-використовувати"></a>
### Коли використовувати

Встановіть `SoundPlayer.SoundLocation`, коли Windows-застосунку потрібне коротке WAV-сповіщення, а відтворення має запускатися окремою явною дією.

<a name="entry-csharp-using-system-media-підключення-в-рушії"></a>
### Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.Media;`
- Збірки `System.Windows.Extensions.dll`
- Збірка перенаправляє типи до іншої DLL `System.Windows.Extensions.dll`

<a name="entry-csharp-using-system-media-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.Media;

System.Console.WriteLine(typeof(SoundPlayer).Name);
```

<a name="entry-csharp-using-system-media-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Media;
using System;

using var player = new SoundPlayer("notice.wav");
Console.WriteLine(player.SoundLocation);
```

<a name="entry-csharp-using-system-media-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Media](https://learn.microsoft.com/dotnet/api/system.media?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-cache"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache)

<a name="entry-csharp-using-system-net-cache-using-systemnetcache"></a>
## `using System.Net.Cache;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-net-cache-призначення"></a>
### Призначення

Політики кешування старого API WebRequest.

Основний тип `HttpRequestCachePolicy`.

<a name="entry-csharp-using-system-net-cache-коли-використовувати"></a>
### Коли використовувати

У старому коді з `WebRequest` використовуйте `HttpRequestCachePolicy`, щоб під час діагностики перевірити режим повторного завантаження ресурсу.

<a name="entry-csharp-using-system-net-cache-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Net.Cache;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Net.Primitives.dll`, `System.Net.Requests.dll`
- Збірка перенаправляє типи до іншої DLL `System.Net.Primitives.dll`, `System.Net.Requests.dll`

<a name="entry-csharp-using-system-net-cache-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Net.Cache;

System.Console.WriteLine(typeof(HttpRequestCachePolicy).Name);
```

<a name="entry-csharp-using-system-net-cache-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Net.Cache;
using System;

var policy = new HttpRequestCachePolicy(HttpRequestCacheLevel.Reload);
Console.WriteLine(policy.Level);
```

<a name="entry-csharp-using-system-net-cache-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Net.Cache](https://learn.microsoft.com/dotnet/api/system.net.cache?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-http-headers"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers)

<a name="entry-csharp-using-system-net-http-headers-using-systemnethttpheaders"></a>
## `using System.Net.Http.Headers;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-net-http-headers-призначення"></a>
### Призначення

Читання й формування типізованих HTTP-заголовків.

Основний тип `MediaTypeHeaderValue`.

<a name="entry-csharp-using-system-net-http-headers-коли-використовувати"></a>
### Коли використовувати

Використовуйте `MediaTypeHeaderValue`, щоб окремо прочитати тип вмісту й кодування з отриманого `Content-Type`.

<a name="entry-csharp-using-system-net-http-headers-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Net.Http.Headers;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Net.Http.dll`
- Збірка перенаправляє типи до іншої DLL `System.Net.Http.dll`

<a name="entry-csharp-using-system-net-http-headers-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Net.Http.Headers;

System.Console.WriteLine(typeof(MediaTypeHeaderValue).Name);
```

<a name="entry-csharp-using-system-net-http-headers-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Net.Http.Headers;
using System;

var type = MediaTypeHeaderValue.Parse("application/json; charset=utf-8");
Console.WriteLine(type.CharSet);
```

<a name="entry-csharp-using-system-net-http-headers-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Net.Http.Headers](https://learn.microsoft.com/dotnet/api/system.net.http.headers?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-http-json"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json)

<a name="entry-csharp-using-system-net-http-json-using-systemnethttpjson"></a>
## `using System.Net.Http.Json;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-net-http-json-призначення"></a>
### Призначення

Серіалізація тіла HTTP-запиту й читання JSON-відповіді.

Основний тип `JsonContent`.

<a name="entry-csharp-using-system-net-http-json-коли-використовувати"></a>
### Коли використовувати

Складіть `JsonContent.Create`, коли DTO потрібно перетворити на JSON-тіло HTTP-запиту й перевірити формат перед відправленням.

<a name="entry-csharp-using-system-net-http-json-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Net.Http.Json;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Net.Http.Json.dll`

<a name="entry-csharp-using-system-net-http-json-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Net.Http.Json;

System.Console.WriteLine(typeof(JsonContent).Name);
```

<a name="entry-csharp-using-system-net-http-json-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Net.Http.Json;
using System;

using var content = JsonContent.Create(new { Count = 3 });
Console.WriteLine(await content.ReadAsStringAsync());
```

<a name="entry-csharp-using-system-net-http-json-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Net.Http.Json](https://learn.microsoft.com/dotnet/api/system.net.http.json?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-http-metrics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics)

<a name="entry-csharp-using-system-net-http-metrics-using-systemnethttpmetrics"></a>
## `using System.Net.Http.Metrics;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-net-http-metrics-призначення"></a>
### Призначення

Додаткові позначки для метрик HTTP-клієнта.

Основний тип `HttpMetricsEnrichmentContext`.

<a name="entry-csharp-using-system-net-http-metrics-коли-використовувати"></a>
### Коли використовувати

Додавайте до метрик запиту мітку з обмеженим набором значень, наприклад назву функції застосунку, через `HttpMetricsEnrichmentContext`.

<a name="entry-csharp-using-system-net-http-metrics-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Net.Http.Metrics;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Net.Http.dll`

<a name="entry-csharp-using-system-net-http-metrics-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Net.Http.Metrics;

System.Console.WriteLine(typeof(HttpMetricsEnrichmentContext).Name);
```

<a name="entry-csharp-using-system-net-http-metrics-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Net.Http.Metrics;
using System;

using var request = new System.Net.Http.HttpRequestMessage();
HttpMetricsEnrichmentContext.AddCallback(request, context => context.AddCustomTag("feature", "example"));
Console.WriteLine("metric callback registered");
```

<a name="entry-csharp-using-system-net-http-metrics-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Net.Http.Metrics](https://learn.microsoft.com/dotnet/api/system.net.http.metrics?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-http"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http)

<a name="entry-csharp-using-system-net-http-using-systemnethttp"></a>
## `using System.Net.Http;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-net-http-призначення"></a>
### Призначення

HTTP-запити, відповіді, скасування й потокове читання.

Основний тип `HttpClient`.

<a name="entry-csharp-using-system-net-http-коли-використовувати"></a>
### Коли використовувати

Складіть `HttpRequestMessage`, коли клієнту потрібно централізовано додати метод, адресу чи заголовки перед асинхронним відправленням через довгоживучий `HttpClient`.

<a name="entry-csharp-using-system-net-http-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Net.Http;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Net.Http.dll`
- Збірка перенаправляє типи до іншої DLL `System.Net.Http.dll`

<a name="entry-csharp-using-system-net-http-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Net.Http;

System.Console.WriteLine(typeof(HttpClient).Name);
```

<a name="entry-csharp-using-system-net-http-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Net.Http;
using System;

using var request = new HttpRequestMessage(HttpMethod.Get, "https://example.invalid/status");
Console.WriteLine(request.Method);
```

<a name="entry-csharp-using-system-net-http-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Net.Http](https://learn.microsoft.com/dotnet/api/system.net.http?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-mail"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail)

<a name="entry-csharp-using-system-net-mail-using-systemnetmail"></a>
## `using System.Net.Mail;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-net-mail-призначення"></a>
### Призначення

Адреси, листи, вкладення й класичний транспорт SMTP.

Основний тип `MailMessage`.

<a name="entry-csharp-using-system-net-mail-коли-використовувати"></a>
### Коли використовувати

Створіть `MailMessage`, коли потрібно підготувати тему, одержувачів і тіло сповіщення для перегляду перед фактичним надсиланням.

<a name="entry-csharp-using-system-net-mail-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Net.Mail;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Net.Mail.dll`
- Збірка перенаправляє типи до іншої DLL `System.Net.Mail.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-mail-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Net.Mail;

System.Console.WriteLine(typeof(MailMessage).Name);
```

<a name="entry-csharp-using-system-net-mail-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Net.Mail;
using System;

using var message = new MailMessage("from@example.invalid", "to@example.invalid", "Test", "Preview");
Console.WriteLine(message.Subject);
```

<a name="entry-csharp-using-system-net-mail-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Net.Mail](https://learn.microsoft.com/dotnet/api/system.net.mail?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-mime"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime)

<a name="entry-csharp-using-system-net-mime-using-systemnetmime"></a>
## `using System.Net.Mime;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-net-mime-призначення"></a>
### Призначення

MIME-типи, параметри вкладень і кодування передавання.

Основний тип `ContentType`.

<a name="entry-csharp-using-system-net-mime-коли-використовувати"></a>
### Коли використовувати

Використовуйте `ContentType`, щоб розібрати MIME-тип текстової частини листа й зберегти значення `charset` окремо.

<a name="entry-csharp-using-system-net-mime-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Net.Mime;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Net.Mail.dll`
- Збірка перенаправляє типи до іншої DLL `System.Net.Mail.dll`

<a name="entry-csharp-using-system-net-mime-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Net.Mime;

System.Console.WriteLine(typeof(ContentType).Name);
```

<a name="entry-csharp-using-system-net-mime-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Net.Mime;
using System;

var mime = new ContentType("text/plain; charset=utf-8");
Console.WriteLine(mime.MediaType);
```

<a name="entry-csharp-using-system-net-mime-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Net.Mime](https://learn.microsoft.com/dotnet/api/system.net.mime?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-networkinformation"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation)

<a name="entry-csharp-using-system-net-networkinformation-using-systemnetnetworkinformation"></a>
## `using System.Net.NetworkInformation;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-net-networkinformation-призначення"></a>
### Призначення

Адреси інтерфейсів, стан мережі й локальна статистика.

Основний тип `PhysicalAddress`.

<a name="entry-csharp-using-system-net-networkinformation-коли-використовувати"></a>
### Коли використовувати

Коли засіб діагностики вимагає перевірити формат вже відомої MAC-адреси, розберіть її через `PhysicalAddress.Parse` і перевірте довжину байтів.

<a name="entry-csharp-using-system-net-networkinformation-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Net.NetworkInformation;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Net.NetworkInformation.dll`, `System.Net.Ping.dll`, `System.Net.Primitives.dll`
- Збірка перенаправляє типи до іншої DLL `System.Net.NetworkInformation.dll`, `System.Net.Ping.dll`, `System.Net.Primitives.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-networkinformation-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Net.NetworkInformation;

System.Console.WriteLine(typeof(PhysicalAddress).Name);
```

<a name="entry-csharp-using-system-net-networkinformation-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Net.NetworkInformation;
using System;

var local = PhysicalAddress.Parse("02-00-00-00-00-01");
Console.WriteLine(local.GetAddressBytes().Length);
```

<a name="entry-csharp-using-system-net-networkinformation-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Net.NetworkInformation](https://learn.microsoft.com/dotnet/api/system.net.networkinformation?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-peertopeer-collaboration"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration)

<a name="entry-csharp-using-system-net-peertopeer-collaboration-using-systemnetpeertopeercollaboration"></a>
## `using System.Net.PeerToPeer.Collaboration;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-net-peertopeer-collaboration-призначення"></a>
### Призначення

Історичні дозволи однорангової взаємодії.

Основний тип `PeerCollaborationPermission`.

<a name="entry-csharp-using-system-net-peertopeer-collaboration-коли-використовувати"></a>
### Коли використовувати

Звіряйте тип `PeerCollaborationPermission` під час аудиту старої Windows-інтеграції однорангових контактів і запрошень.

<a name="entry-csharp-using-system-net-peertopeer-collaboration-підключення-в-рушії"></a>
### Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.Net.PeerToPeer.Collaboration;`
- Збірки `System.Security.Permissions.dll`
- Збірка перенаправляє типи до іншої DLL `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-peertopeer-collaboration-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.Net.PeerToPeer.Collaboration;

System.Console.WriteLine(typeof(PeerCollaborationPermission).Name);
```

<a name="entry-csharp-using-system-net-peertopeer-collaboration-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Net.PeerToPeer.Collaboration;
using System;

Console.WriteLine(typeof(PeerCollaborationPermission).Name);
```

<a name="entry-csharp-using-system-net-peertopeer-collaboration-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Net.PeerToPeer.Collaboration](https://learn.microsoft.com/dotnet/api/system.net.peertopeer.collaboration?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-peertopeer"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer)

<a name="entry-csharp-using-system-net-peertopeer-using-systemnetpeertopeer"></a>
## `using System.Net.PeerToPeer;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-net-peertopeer-призначення"></a>
### Призначення

Застарілі дозволи PNRP для старих збірок.

Основний тип `PnrpPermission`.

<a name="entry-csharp-using-system-net-peertopeer-коли-використовувати"></a>
### Коли використовувати

Перевіряйте `PnrpScope` під час перенесення коду .NET Framework, що колись реєстрував однорангові імена через PNRP.

<a name="entry-csharp-using-system-net-peertopeer-підключення-в-рушії"></a>
### Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.Net.PeerToPeer;`
- Збірки `System.Security.Permissions.dll`
- Збірка перенаправляє типи до іншої DLL `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-peertopeer-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.Net.PeerToPeer;

System.Console.WriteLine(typeof(PnrpPermission).Name);
```

<a name="entry-csharp-using-system-net-peertopeer-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Net.PeerToPeer;
using System;

var scope = PnrpScope.All;
Console.WriteLine(scope);
```

<a name="entry-csharp-using-system-net-peertopeer-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Net.PeerToPeer](https://learn.microsoft.com/dotnet/api/system.net.peertopeer?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-quic"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic)

<a name="entry-csharp-using-system-net-quic-using-systemnetquic"></a>
## `using System.Net.Quic;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-net-quic-призначення"></a>
### Призначення

З’єднання QUIC і кілька потоків усередині з’єднання.

Основний тип `QuicConnection`.

<a name="entry-csharp-using-system-net-quic-коли-використовувати"></a>
### Коли використовувати

Перевіряйте `QuicConnection.IsSupported` перед вибором QUIC-транспорту на поточній ОС і передбачайте інший транспорт за відсутності підтримки.

<a name="entry-csharp-using-system-net-quic-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Net.Quic;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Net.Quic.dll`

<a name="entry-csharp-using-system-net-quic-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Net.Quic;

System.Console.WriteLine(typeof(QuicConnection).Name);
```

<a name="entry-csharp-using-system-net-quic-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Net.Quic;
using System;

Console.WriteLine(QuicConnection.IsSupported);
```

<a name="entry-csharp-using-system-net-quic-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Net.Quic](https://learn.microsoft.com/dotnet/api/system.net.quic?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-security"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security)

<a name="entry-csharp-using-system-net-security-using-systemnetsecurity"></a>
## `using System.Net.Security;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-net-security-призначення"></a>
### Призначення

Налаштування TLS й автентифікації захищених потоків.

Основний тип `SslClientAuthenticationOptions`.

<a name="entry-csharp-using-system-net-security-коли-використовувати"></a>
### Коли використовувати

Задавайте справжнє очікуване DNS-ім’я сервера в `SslClientAuthenticationOptions.TargetHost`, коли застосунок сам керує клієнтським TLS через `SslStream`.

<a name="entry-csharp-using-system-net-security-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Net.Security;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Net.Primitives.dll`, `System.Net.Security.dll`
- Збірка перенаправляє типи до іншої DLL `System.Net.Primitives.dll`, `System.Net.Security.dll`

<a name="entry-csharp-using-system-net-security-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Net.Security;

System.Console.WriteLine(typeof(SslClientAuthenticationOptions).Name);
```

<a name="entry-csharp-using-system-net-security-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Net.Security;
using System;

var options = new SslClientAuthenticationOptions { TargetHost = "example.invalid" };
Console.WriteLine(options.TargetHost);
```

<a name="entry-csharp-using-system-net-security-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Net.Security](https://learn.microsoft.com/dotnet/api/system.net.security?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-serversentevents"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents)

<a name="entry-csharp-using-system-net-serversentevents-using-systemnetserversentevents"></a>
## `using System.Net.ServerSentEvents;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-net-serversentevents-призначення"></a>
### Призначення

Читання й формування потоку подій Server-Sent Events.

Основний тип `SseParser`.

<a name="entry-csharp-using-system-net-serversentevents-коли-використовувати"></a>
### Коли використовувати

Використовуйте `SseParser`, коли сервер повертає довгий текстовий потік `text/event-stream`, а клієнт має обробляти завершені події по одній.

<a name="entry-csharp-using-system-net-serversentevents-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Net.ServerSentEvents;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Net.ServerSentEvents.dll`

<a name="entry-csharp-using-system-net-serversentevents-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Net.ServerSentEvents;

System.Console.WriteLine(typeof(SseParser).Name);
```

<a name="entry-csharp-using-system-net-serversentevents-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Net.ServerSentEvents;
using System;

using var stream = new System.IO.MemoryStream("data: ready\n\n"u8.ToArray());
foreach (var item in SseParser.Create(stream).Enumerate())
    Console.WriteLine(item.Data);
```

<a name="entry-csharp-using-system-net-serversentevents-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Net.ServerSentEvents](https://learn.microsoft.com/dotnet/api/system.net.serversentevents?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-sockets"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets)

<a name="entry-csharp-using-system-net-sockets-using-systemnetsockets"></a>
## `using System.Net.Sockets;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-net-sockets-призначення"></a>
### Призначення

Транспортні точки й низькорівневі мережеві сокети.

Основний тип `Socket`.

<a name="entry-csharp-using-system-net-sockets-коли-використовувати"></a>
### Коли використовувати

Використовуйте `Socket`, коли протокол потребує явного керування сімейством адрес, типом потоку й синхронними або асинхронними операціями TCP.

<a name="entry-csharp-using-system-net-sockets-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Net.Sockets;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Net.Primitives.dll`, `System.Net.Sockets.dll`
- Збірка перенаправляє типи до іншої DLL `System.Net.Primitives.dll`, `System.Net.Sockets.dll`

<a name="entry-csharp-using-system-net-sockets-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Net.Sockets;

System.Console.WriteLine(typeof(Socket).Name);
```

<a name="entry-csharp-using-system-net-sockets-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Net.Sockets;
using System;

using var socket = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
Console.WriteLine(socket.SocketType);
```

<a name="entry-csharp-using-system-net-sockets-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Net.Sockets](https://learn.microsoft.com/dotnet/api/system.net.sockets?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-websockets"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets)

<a name="entry-csharp-using-system-net-websockets-using-systemnetwebsockets"></a>
## `using System.Net.WebSockets;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-net-websockets-призначення"></a>
### Призначення

З’єднання WebSocket, повідомлення й стани закриття.

Основний тип `ClientWebSocket`.

<a name="entry-csharp-using-system-net-websockets-коли-використовувати"></a>
### Коли використовувати

Перевіряйте `ClientWebSocket.State` у клієнті живих оновлень перед читанням або закриттям двонапрямного каналу.

<a name="entry-csharp-using-system-net-websockets-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Net.WebSockets;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Net.HttpListener.dll`, `System.Net.WebSockets.Client.dll`, `System.Net.WebSockets.dll`
- Збірка перенаправляє типи до іншої DLL `System.Net.HttpListener.dll`, `System.Net.WebSockets.Client.dll`, `System.Net.WebSockets.dll`

<a name="entry-csharp-using-system-net-websockets-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Net.WebSockets;

System.Console.WriteLine(typeof(ClientWebSocket).Name);
```

<a name="entry-csharp-using-system-net-websockets-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Net.WebSockets;
using System;

using var socket = new ClientWebSocket();
Console.WriteLine(socket.State);
```

<a name="entry-csharp-using-system-net-websockets-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Net.WebSockets](https://learn.microsoft.com/dotnet/api/system.net.websockets?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net)

<a name="entry-csharp-using-system-net-using-systemnet"></a>
## `using System.Net;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-net-призначення"></a>
### Призначення

IP-адреси, мережеві точки й параметри з’єднання.

Основний тип `IPAddress`.

<a name="entry-csharp-using-system-net-коли-використовувати"></a>
### Коли використовувати

Коли локальний сервіс має бути доступним лише з цього комп’ютера, задайте адресу `IPAddress.Loopback` і конкретний порт у `IPEndPoint`.

<a name="entry-csharp-using-system-net-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Net;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Net.HttpListener.dll`, `System.Net.NameResolution.dll`, `System.Net.Primitives.dll`, `System.Net.Requests.dll`, `System.Net.WebClient.dll`, `System.Net.WebHeaderCollection.dll`, `System.Net.WebProxy.dll`, `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Net.HttpListener.dll`, `System.Net.NameResolution.dll`, `System.Net.Primitives.dll`, `System.Net.Requests.dll`, `System.Net.WebClient.dll`, `System.Net.WebHeaderCollection.dll`, `System.Net.WebProxy.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Net;

System.Console.WriteLine(typeof(IPAddress).Name);
```

<a name="entry-csharp-using-system-net-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Net;
using System;

var endpoint = new IPEndPoint(IPAddress.Loopback, 8080);
Console.WriteLine(endpoint.Port);
```

<a name="entry-csharp-using-system-net-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Net](https://learn.microsoft.com/dotnet/api/system.net?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-numerics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics)

<a name="entry-csharp-using-system-numerics-using-systemnumerics"></a>
## `using System.Numerics;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-numerics-призначення"></a>
### Призначення

Великі цілі, комплексні числа й числові вектори.

Основний тип `BigInteger`.

<a name="entry-csharp-using-system-numerics-коли-використовувати"></a>
### Коли використовувати

Для лічильника чи розрахунку, результат якого може вийти за межі `long`, використовуйте `BigInteger` і перевіряйте межі перед перетворенням назад.

<a name="entry-csharp-using-system-numerics-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Numerics;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`, `System.Runtime.Numerics.dll`
- Збірка перенаправляє типи до іншої DLL `System.Numerics.Vectors.dll`, `System.Private.CoreLib.dll`, `System.Runtime.Numerics.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-numerics-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Numerics;

System.Console.WriteLine(typeof(BigInteger).Name);
```

<a name="entry-csharp-using-system-numerics-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Numerics;
using System;

BigInteger total = BigInteger.Pow(2, 80);
Console.WriteLine(total > long.MaxValue);
```

<a name="entry-csharp-using-system-numerics-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Numerics](https://learn.microsoft.com/dotnet/api/system.numerics?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection-emit"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit)

<a name="entry-csharp-using-system-reflection-emit-using-systemreflectionemit"></a>
## `using System.Reflection.Emit;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-emit-призначення"></a>
### Призначення

Створення методів під час виконання й генерація IL.

Основний тип `DynamicMethod`.

<a name="entry-csharp-using-system-reflection-emit-коли-використовувати"></a>
### Коли використовувати

У рушії з підтримкою генерації коду використовуйте `DynamicMethod`, коли простий делегат потрібно побудувати з IL під час виконання та викликати багаторазово.

<a name="entry-csharp-using-system-reflection-emit-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Reflection.Emit;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`, `System.Reflection.Emit.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`, `System.Reflection.Emit.ILGeneration.dll`, `System.Reflection.Emit.Lightweight.dll`, `System.Reflection.Emit.dll`, `System.Reflection.Primitives.dll`

<a name="entry-csharp-using-system-reflection-emit-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Reflection.Emit;

System.Console.WriteLine(typeof(DynamicMethod).Name);
```

<a name="entry-csharp-using-system-reflection-emit-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Reflection.Emit;
using System;

var method = new DynamicMethod("Constant", typeof(int), Type.EmptyTypes);
var il = method.GetILGenerator();
il.Emit(OpCodes.Ldc_I4, 42);
il.Emit(OpCodes.Ret);
Console.WriteLine(method.CreateDelegate<Func<int>>()());
```

<a name="entry-csharp-using-system-reflection-emit-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Reflection.Emit](https://learn.microsoft.com/dotnet/api/system.reflection.emit?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection-metadata-ecma335"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335)

<a name="entry-csharp-using-system-reflection-metadata-ecma335-using-systemreflectionmetadataecma335"></a>
## `using System.Reflection.Metadata.Ecma335;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-metadata-ecma335-призначення"></a>
### Призначення

Побудова й розбір таблиць і токенів ECMA-335.

Основний тип `MetadataBuilder`.

<a name="entry-csharp-using-system-reflection-metadata-ecma335-коли-використовувати"></a>
### Коли використовувати

Для генератора метаданих .NET використовуйте `MetadataBuilder.GetOrAddString`, щоб отримати посилання на рядок в області рядків для запису таблиці.

<a name="entry-csharp-using-system-reflection-metadata-ecma335-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Reflection.Metadata.Ecma335;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Reflection.Metadata.dll`

<a name="entry-csharp-using-system-reflection-metadata-ecma335-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Reflection.Metadata.Ecma335;

System.Console.WriteLine(typeof(MetadataBuilder).Name);
```

<a name="entry-csharp-using-system-reflection-metadata-ecma335-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Reflection.Metadata.Ecma335;
using System;

var tables = new MetadataBuilder();
var name = tables.GetOrAddString("Example");
Console.WriteLine(name.IsNil);
```

<a name="entry-csharp-using-system-reflection-metadata-ecma335-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Reflection.Metadata.Ecma335](https://learn.microsoft.com/dotnet/api/system.reflection.metadata.ecma335?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection-metadata"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata)

<a name="entry-csharp-using-system-reflection-metadata-using-systemreflectionmetadata"></a>
## `using System.Reflection.Metadata;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-metadata-призначення"></a>
### Призначення

Читання й створення метаданих без запуску цільової збірки.

Основний тип `BlobBuilder`.

<a name="entry-csharp-using-system-reflection-metadata-коли-використовувати"></a>
### Коли використовувати

Використовуйте `BlobBuilder`, коли бібліотека інспекції збірок має зібрати точну послідовність байтів для блоку метаданих.

<a name="entry-csharp-using-system-reflection-metadata-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Reflection.Metadata;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`, `System.Reflection.Metadata.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-reflection-metadata-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Reflection.Metadata;

System.Console.WriteLine(typeof(BlobBuilder).Name);
```

<a name="entry-csharp-using-system-reflection-metadata-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Reflection.Metadata;
using System;

var blob = new BlobBuilder();
blob.WriteByte(42);
Console.WriteLine(blob.Count);
```

<a name="entry-csharp-using-system-reflection-metadata-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Reflection.Metadata](https://learn.microsoft.com/dotnet/api/system.reflection.metadata?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection-portableexecutable"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable)

<a name="entry-csharp-using-system-reflection-portableexecutable-using-systemreflectionportableexecutable"></a>
## `using System.Reflection.PortableExecutable;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-portableexecutable-призначення"></a>
### Призначення

Читання заголовків PE і CLR у EXE й DLL.

Основний тип `PEReader`.

<a name="entry-csharp-using-system-reflection-portableexecutable-коли-використовувати"></a>
### Коли використовувати

Для перевірки DLL на диску відкрийте її через `PEReader` і подивіться `HasMetadata` перед читанням таблиць .NET.

<a name="entry-csharp-using-system-reflection-portableexecutable-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Reflection.PortableExecutable;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Reflection.Metadata.dll`

<a name="entry-csharp-using-system-reflection-portableexecutable-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Reflection.PortableExecutable;

System.Console.WriteLine(typeof(PEReader).Name);
```

<a name="entry-csharp-using-system-reflection-portableexecutable-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Reflection.PortableExecutable;
using System;

using var file = System.IO.File.OpenRead(typeof(object).Assembly.Location);
using var pe = new PEReader(file);
Console.WriteLine(pe.HasMetadata);
```

<a name="entry-csharp-using-system-reflection-portableexecutable-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Reflection.PortableExecutable](https://learn.microsoft.com/dotnet/api/system.reflection.portableexecutable?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection)

<a name="entry-csharp-using-system-reflection-using-systemreflection"></a>
## `using System.Reflection;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-призначення"></a>
### Призначення

Інспекція типів CLR, атрибутів, конструкторів і членів.

Основний тип `BindingFlags`.

<a name="entry-csharp-using-system-reflection-коли-використовувати"></a>
### Коли використовувати

Коли невідомий до виконання тип має надати властивість для діагностики, використовуйте `GetProperty` з точними `BindingFlags` і враховуйте відсутність збігу.

<a name="entry-csharp-using-system-reflection-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Reflection;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Reflection.DispatchProxy.dll`, `System.Reflection.Metadata.dll`, `System.Reflection.TypeExtensions.dll`
- Збірка перенаправляє типи до іншої DLL `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Reflection.DispatchProxy.dll`, `System.Reflection.TypeExtensions.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-reflection-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Reflection;

System.Console.WriteLine(typeof(BindingFlags).Name);
```

<a name="entry-csharp-using-system-reflection-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Reflection;
using System;

var property = typeof(string).GetProperty("Length", BindingFlags.Instance | BindingFlags.Public);
Console.WriteLine(property?.PropertyType.Name);
```

<a name="entry-csharp-using-system-reflection-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Reflection](https://learn.microsoft.com/dotnet/api/system.reflection?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-resources"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources)

<a name="entry-csharp-using-system-resources-using-systemresources"></a>
## `using System.Resources;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-resources-призначення"></a>
### Призначення

Читання й вибір локалізованих ресурсів збірок.

Основний тип `ResourceWriter`.

<a name="entry-csharp-using-system-resources-коли-використовувати"></a>
### Коли використовувати

Використовуйте `ResourceWriter`, коли потрібно створити двійковий `.resources` з ключами та значеннями, наприклад зі словника текстів інтерфейсу.

<a name="entry-csharp-using-system-resources-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Resources;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`, `System.Resources.Writer.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`, `System.Resources.Writer.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-resources-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Resources;

System.Console.WriteLine(typeof(ResourceWriter).Name);
```

<a name="entry-csharp-using-system-resources-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Resources;
using System;

using var data = new System.IO.MemoryStream();
using var writer = new ResourceWriter(data);
writer.AddResource("Message", "Ready");
writer.Generate();
Console.WriteLine(data.Length > 0);
```

<a name="entry-csharp-using-system-resources-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Resources](https://learn.microsoft.com/dotnet/api/system.resources?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-compilerservices"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices)

<a name="entry-csharp-using-system-runtime-compilerservices-using-systemruntimecompilerservices"></a>
## `using System.Runtime.CompilerServices;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-compilerservices-призначення"></a>
### Призначення

Атрибути й допоміжні типи компілятора та CLR.

Основний тип `CallerMemberNameAttribute`.

<a name="entry-csharp-using-system-runtime-compilerservices-коли-використовувати"></a>
### Коли використовувати

Позначте необов’язковий параметр `[CallerMemberName]`, коли допоміжний метод журналу повинен отримувати ім’я виклику без ручних рядків.

<a name="entry-csharp-using-system-runtime-compilerservices-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Runtime.CompilerServices;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Linq.Expressions.dll`, `System.Private.CoreLib.dll`, `System.Runtime.CompilerServices.VisualC.dll`, `System.Runtime.InteropServices.dll`
- Збірка перенаправляє типи до іншої DLL `System.Diagnostics.Contracts.dll`, `System.Linq.Expressions.dll`, `System.Private.CoreLib.dll`, `System.Runtime.CompilerServices.VisualC.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-compilerservices-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Runtime.CompilerServices;

System.Console.WriteLine(typeof(CallerMemberNameAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-compilerservices-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.CompilerServices;
using System;

void ShowCaller([CallerMemberName] string caller = "") => Console.WriteLine(caller);
void Update() => ShowCaller();
Update();
```

<a name="entry-csharp-using-system-runtime-compilerservices-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Runtime.CompilerServices](https://learn.microsoft.com/dotnet/api/system.runtime.compilerservices?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-constrainedexecution"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution)

<a name="entry-csharp-using-system-runtime-constrainedexecution-using-systemruntimeconstrainedexecution"></a>
## `using System.Runtime.ConstrainedExecution;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-constrainedexecution-призначення"></a>
### Призначення

Застарілі контракти надійності й позначки обмеженого виконання.

Основний тип `Cer`.

<a name="entry-csharp-using-system-runtime-constrainedexecution-коли-використовувати"></a>
### Коли використовувати

У коді сумісності переглядайте `Cer` і старі атрибути надійності під час перенесення бібліотеки з .NET Framework та перевіряйте гарантії цільового рантайму.

<a name="entry-csharp-using-system-runtime-constrainedexecution-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Runtime.ConstrainedExecution;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-constrainedexecution-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Runtime.ConstrainedExecution;

System.Console.WriteLine(typeof(Cer).Name);
```

<a name="entry-csharp-using-system-runtime-constrainedexecution-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.ConstrainedExecution;
using System;

Console.WriteLine(Cer.Success);
```

<a name="entry-csharp-using-system-runtime-constrainedexecution-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Runtime.ConstrainedExecution](https://learn.microsoft.com/dotnet/api/system.runtime.constrainedexecution?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-exceptionservices"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices)

<a name="entry-csharp-using-system-runtime-exceptionservices-using-systemruntimeexceptionservices"></a>
## `using System.Runtime.ExceptionServices;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-exceptionservices-призначення"></a>
### Призначення

Перенесення винятку зі збереженням відомостей про виникнення.

Основний тип `ExceptionDispatchInfo`.

<a name="entry-csharp-using-system-runtime-exceptionservices-коли-використовувати"></a>
### Коли використовувати

Використовуйте `ExceptionDispatchInfo.Capture`, коли виняток потрібно зберегти для подальшого повторного викидання зі збереженням початкового стека.

<a name="entry-csharp-using-system-runtime-exceptionservices-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Runtime.ExceptionServices;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-exceptionservices-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Runtime.ExceptionServices;

System.Console.WriteLine(typeof(ExceptionDispatchInfo).Name);
```

<a name="entry-csharp-using-system-runtime-exceptionservices-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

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

<a name="entry-csharp-using-system-runtime-exceptionservices-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Runtime.ExceptionServices](https://learn.microsoft.com/dotnet/api/system.runtime.exceptionservices?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-comtypes"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes)

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-using-systemruntimeinteropservicescomtypes"></a>
## `using System.Runtime.InteropServices.ComTypes;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-призначення"></a>
### Призначення

COM-інтерфейси й структури для взаємодії з Windows.

Основний тип `STATSTG`.

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-коли-використовувати"></a>
### Коли використовувати

Коли Windows-компонент повертає `IStream.Stat`, читайте розмір його потоку з `STATSTG.cbSize`.

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Runtime.InteropServices.ComTypes;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Runtime.InteropServices.ComTypes;

System.Console.WriteLine(typeof(STATSTG).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.InteropServices.ComTypes;
using System;

var storage = new STATSTG { cbSize = 128 };
Console.WriteLine(storage.cbSize);
```

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Runtime.InteropServices.ComTypes](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.comtypes?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-java"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java)

<a name="entry-csharp-using-system-runtime-interopservices-java-using-systemruntimeinteropservicesjava"></a>
## `using System.Runtime.InteropServices.Java;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-java-призначення"></a>
### Призначення

Інфраструктура CLR для взаємодії з Java.

Основний тип `JavaMarshal`.

<a name="entry-csharp-using-system-runtime-interopservices-java-коли-використовувати"></a>
### Коли використовувати

Вивчайте `JavaMarshal` у платформному коді, коли адаптер має передавати значення між .NET і Java та цільовий рантайм підтримує цей міст.

<a name="entry-csharp-using-system-runtime-interopservices-java-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Runtime.InteropServices.Java;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-interopservices-java-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Runtime.InteropServices.Java;

System.Console.WriteLine(typeof(JavaMarshal).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-java-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.InteropServices.Java;
using System;

Console.WriteLine(typeof(JavaMarshal).Assembly.GetName().Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-java-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Runtime.InteropServices.Java](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.java?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-javascript"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript)

<a name="entry-csharp-using-system-runtime-interopservices-javascript-using-systemruntimeinteropservicesjavascript"></a>
## `using System.Runtime.InteropServices.JavaScript;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-javascript-призначення"></a>
### Призначення

Зв’язок .NET і JavaScript у браузері та WebAssembly.

Основний тип `JSImportAttribute`.

<a name="entry-csharp-using-system-runtime-interopservices-javascript-коли-використовувати"></a>
### Коли використовувати

Додавайте `JSImport` до відповідної часткової декларації, коли застосунку браузерного .NET потрібно викликати функцію імпортованого JS-модуля.

<a name="entry-csharp-using-system-runtime-interopservices-javascript-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Runtime.InteropServices.JavaScript;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Runtime.InteropServices.JavaScript.dll`

<a name="entry-csharp-using-system-runtime-interopservices-javascript-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Runtime.InteropServices.JavaScript;

System.Console.WriteLine(typeof(JSImportAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-javascript-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.InteropServices.JavaScript;
using System;

Console.WriteLine(typeof(JSImportAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-javascript-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Runtime.InteropServices.JavaScript](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.javascript?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-marshalling"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling)

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-using-systemruntimeinteropservicesmarshalling"></a>
## `using System.Runtime.InteropServices.Marshalling;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-призначення"></a>
### Призначення

Налаштування перетворення даних під час переходу до нативного коду.

Основний тип `MarshalUsingAttribute`.

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-коли-використовувати"></a>
### Коли використовувати

Використовуйте `MarshalUsingAttribute`, коли для параметра нативного виклику потрібно явно вказати спосіб перетворення, наприклад кодування рядка в UTF-8.

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Runtime.InteropServices.Marshalling;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Runtime.InteropServices.Marshalling;

System.Console.WriteLine(typeof(MarshalUsingAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.InteropServices.Marshalling;
using System;

var rule = new MarshalUsingAttribute(typeof(Utf8StringMarshaller));
Console.WriteLine(rule.NativeType?.Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Runtime.InteropServices.Marshalling](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.marshalling?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-objectivec"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec)

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-using-systemruntimeinteropservicesobjectivec"></a>
## `using System.Runtime.InteropServices.ObjectiveC;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-призначення"></a>
### Призначення

Відстеження об’єктів Objective-C на платформах Apple.

Основний тип `ObjectiveCTrackedTypeAttribute`.

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-коли-використовувати"></a>
### Коли використовувати

Звіряйте `ObjectiveCTrackedTypeAttribute` у платформному шарі Apple, коли потрібно перевірити типи, які середовище відстежує під час взаємодії з Objective-C.

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Runtime.InteropServices.ObjectiveC;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Runtime.InteropServices.ObjectiveC;

System.Console.WriteLine(typeof(ObjectiveCTrackedTypeAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.InteropServices.ObjectiveC;
using System;

Console.WriteLine(typeof(ObjectiveCTrackedTypeAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Runtime.InteropServices.ObjectiveC](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.objectivec?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-swift"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift)

<a name="entry-csharp-using-system-runtime-interopservices-swift-using-systemruntimeinteropservicesswift"></a>
## `using System.Runtime.InteropServices.Swift;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-swift-призначення"></a>
### Призначення

Значення для викликів за угодою Swift.

Основний тип `SwiftError`.

<a name="entry-csharp-using-system-runtime-interopservices-swift-коли-використовувати"></a>
### Коли використовувати

Використовуйте `SwiftError` на межі Swift ABI, коли декларація нативної функції повинна представити спеціальний аргумент помилки Swift.

<a name="entry-csharp-using-system-runtime-interopservices-swift-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Runtime.InteropServices.Swift;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-interopservices-swift-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Runtime.InteropServices.Swift;

System.Console.WriteLine(typeof(SwiftError).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-swift-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.InteropServices.Swift;
using System;

Console.WriteLine(typeof(SwiftError).IsValueType);
```

<a name="entry-csharp-using-system-runtime-interopservices-swift-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Runtime.InteropServices.Swift](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.swift?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices)

<a name="entry-csharp-using-system-runtime-interopservices-using-systemruntimeinteropservices"></a>
## `using System.Runtime.InteropServices;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-призначення"></a>
### Призначення

Відомості про платформу й взаємодія з нативним кодом.

Основний тип `RuntimeInformation`.

<a name="entry-csharp-using-system-runtime-interopservices-коли-використовувати"></a>
### Коли використовувати

Перевіряйте `RuntimeInformation.ProcessArchitecture`, коли застосунок має вибрати збірку нативної бібліотеки для архітектури саме поточного процесу.

<a name="entry-csharp-using-system-runtime-interopservices-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Runtime.InteropServices;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Collections.Immutable.dll`, `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Text.Json.dll`
- Збірка перенаправляє типи до іншої DLL `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-interopservices-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Runtime.InteropServices;

System.Console.WriteLine(typeof(RuntimeInformation).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.InteropServices;
using System;

Console.WriteLine(RuntimeInformation.ProcessArchitecture);
```

<a name="entry-csharp-using-system-runtime-interopservices-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Runtime.InteropServices](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-intrinsics-arm"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm)

<a name="entry-csharp-using-system-runtime-intrinsics-arm-using-systemruntimeintrinsicsarm"></a>
## `using System.Runtime.Intrinsics.Arm;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-intrinsics-arm-призначення"></a>
### Призначення

Векторні інструкції й можливості ARM.

Основний тип `AdvSimd`.

<a name="entry-csharp-using-system-runtime-intrinsics-arm-коли-використовувати"></a>
### Коли використовувати

Перед виконанням інструкцій ARM Advanced SIMD вибирайте відповідну гілку за `AdvSimd.IsSupported` і залишайте переносимий шлях для іншого обладнання.

<a name="entry-csharp-using-system-runtime-intrinsics-arm-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Runtime.Intrinsics.Arm;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-intrinsics-arm-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Runtime.Intrinsics.Arm;

System.Console.WriteLine(typeof(AdvSimd).Name);
```

<a name="entry-csharp-using-system-runtime-intrinsics-arm-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.Intrinsics.Arm;
using System;

Console.WriteLine(AdvSimd.IsSupported);
```

<a name="entry-csharp-using-system-runtime-intrinsics-arm-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Runtime.Intrinsics.Arm](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.arm?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-intrinsics-wasm"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm)

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-using-systemruntimeintrinsicswasm"></a>
## `using System.Runtime.Intrinsics.Wasm;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-призначення"></a>
### Призначення

Запаковані SIMD-інструкції WebAssembly.

Основний тип `PackedSimd`.

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-коли-використовувати"></a>
### Коли використовувати

Під час оптимізації браузерного WebAssembly перевіряйте `PackedSimd.IsSupported` перед вибором операцій з упакованими векторами.

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Runtime.Intrinsics.Wasm;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Runtime.Intrinsics.Wasm;

System.Console.WriteLine(typeof(PackedSimd).Name);
```

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.Intrinsics.Wasm;
using System;

Console.WriteLine(PackedSimd.IsSupported);
```

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Runtime.Intrinsics.Wasm](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.wasm?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-intrinsics-x86"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86)

<a name="entry-csharp-using-system-runtime-intrinsics-x86-using-systemruntimeintrinsicsx86"></a>
## `using System.Runtime.Intrinsics.X86;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-intrinsics-x86-призначення"></a>
### Призначення

Векторні команди й можливості x86 та x64.

Основний тип `Avx2`.

<a name="entry-csharp-using-system-runtime-intrinsics-x86-коли-використовувати"></a>
### Коли використовувати

Перевіряйте `Avx2.IsSupported`, коли цикл обробки даних має окрему прискорену реалізацію AVX2 і переносимий варіант.

<a name="entry-csharp-using-system-runtime-intrinsics-x86-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Runtime.Intrinsics.X86;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-intrinsics-x86-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Runtime.Intrinsics.X86;

System.Console.WriteLine(typeof(Avx2).Name);
```

<a name="entry-csharp-using-system-runtime-intrinsics-x86-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.Intrinsics.X86;
using System;

Console.WriteLine(Avx2.IsSupported);
```

<a name="entry-csharp-using-system-runtime-intrinsics-x86-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Runtime.Intrinsics.X86](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.x86?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-intrinsics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics)

<a name="entry-csharp-using-system-runtime-intrinsics-using-systemruntimeintrinsics"></a>
## `using System.Runtime.Intrinsics;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-intrinsics-призначення"></a>
### Призначення

Вектори фіксованої ширини для паралельної обробки даних.

Основний тип `Vector128`.

<a name="entry-csharp-using-system-runtime-intrinsics-коли-використовувати"></a>
### Коли використовувати

Беріть `Vector128`, коли оптимізований цикл обробляє кілька однотипних елементів за раз і його доцільність підтверджено замірами.

<a name="entry-csharp-using-system-runtime-intrinsics-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Runtime.Intrinsics;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-intrinsics-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Runtime.Intrinsics;

System.Console.WriteLine(typeof(Vector128).Name);
```

<a name="entry-csharp-using-system-runtime-intrinsics-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.Intrinsics;
using System;

var vector = Vector128.Create(4);
Console.WriteLine(vector.GetElement(0));
```

<a name="entry-csharp-using-system-runtime-intrinsics-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Runtime.Intrinsics](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-loader"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader)

<a name="entry-csharp-using-system-runtime-loader-using-systemruntimeloader"></a>
## `using System.Runtime.Loader;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-loader-призначення"></a>
### Призначення

Контексти завантаження збірок і знаходження залежностей.

Основний тип `AssemblyLoadContext`.

<a name="entry-csharp-using-system-runtime-loader-коли-використовувати"></a>
### Коли використовувати

Перевіряйте `AssemblyLoadContext.GetLoadContext`, коли в застосунку з плагінами потрібно з’ясувати, у якому контексті опинилася конкретна збірка.

<a name="entry-csharp-using-system-runtime-loader-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Runtime.Loader;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-loader-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Runtime.Loader;

System.Console.WriteLine(typeof(AssemblyLoadContext).Name);
```

<a name="entry-csharp-using-system-runtime-loader-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.Loader;
using System;

var current = AssemblyLoadContext.GetLoadContext(typeof(object).Assembly);
Console.WriteLine(current?.Name);
```

<a name="entry-csharp-using-system-runtime-loader-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Runtime.Loader](https://learn.microsoft.com/dotnet/api/system.runtime.loader?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-remoting"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting)

<a name="entry-csharp-using-system-runtime-remoting-using-systemruntimeremoting"></a>
## `using System.Runtime.Remoting;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-remoting-призначення"></a>
### Призначення

Сумісні типи старого .NET Remoting, зокрема ObjectHandle.

Основний тип `ObjectHandle`.

<a name="entry-csharp-using-system-runtime-remoting-коли-використовувати"></a>
### Коли використовувати

Викликайте `ObjectHandle.Unwrap` лише в коді сумісності, де старий інтерфейс активації досі повертає обгорнуте значення.

<a name="entry-csharp-using-system-runtime-remoting-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Runtime.Remoting;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-remoting-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Runtime.Remoting;

System.Console.WriteLine(typeof(ObjectHandle).Name);
```

<a name="entry-csharp-using-system-runtime-remoting-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.Remoting;
using System;

var handle = new ObjectHandle("hello");
Console.WriteLine(handle.Unwrap());
```

<a name="entry-csharp-using-system-runtime-remoting-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Runtime.Remoting](https://learn.microsoft.com/dotnet/api/system.runtime.remoting?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization-datacontracts"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts)

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-using-systemruntimeserializationdatacontracts"></a>
## `using System.Runtime.Serialization.DataContracts;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-призначення"></a>
### Призначення

Інфраструктура метаданих контрактів серіалізації.

Основний тип `DataContract`.

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-коли-використовувати"></a>
### Коли використовувати

Перевіряйте тип `DataContract`, коли досліджуєте реалізацію серіалізації або сумісність збірки з внутрішнім представленням контрактів.

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Runtime.Serialization.DataContracts;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.DataContractSerialization.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.DataContractSerialization.dll`

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Runtime.Serialization.DataContracts;

System.Console.WriteLine(typeof(DataContract).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.Serialization.DataContracts;
using System;

Console.WriteLine(typeof(DataContract).FullName);
```

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Runtime.Serialization.DataContracts](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.datacontracts?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization-formatters-binary"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary)

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-using-systemruntimeserializationformattersbinary"></a>
## `using System.Runtime.Serialization.Formatters.Binary;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-призначення"></a>
### Призначення

Застарілий BinaryFormatter, важливий під час міграції старого коду.

Основний тип `BinaryFormatter`.

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-коли-використовувати"></a>
### Коли використовувати

Згадки про `BinaryFormatter` шукайте під час міграції старого формату та плануйте заміну на підтримувану серіалізацію зі схемою.

У .NET 10 штатні методи серіалізації BinaryFormatter завершуються PlatformNotSupportedException.

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Runtime.Serialization.Formatters.Binary;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Runtime.Serialization.Formatters.dll`
- Збірка перенаправляє типи до іншої DLL `System.Runtime.Serialization.Formatters.dll`

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Runtime.Serialization.Formatters.Binary;

#pragma warning disable SYSLIB0011
System.Console.WriteLine(typeof(BinaryFormatter).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.Serialization.Formatters.Binary;
using System;

#pragma warning disable SYSLIB0011
Console.WriteLine(typeof(BinaryFormatter).Name);
#pragma warning restore SYSLIB0011
```

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · BinaryFormatter](https://learn.microsoft.com/dotnet/standard/serialization/binaryformatter-migration-guide)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization-formatters"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters)

<a name="entry-csharp-using-system-runtime-serialization-formatters-using-systemruntimeserializationformatters"></a>
## `using System.Runtime.Serialization.Formatters;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-formatters-призначення"></a>
### Призначення

Сумісні переліки старих форматерів.

Основний тип `TypeFilterLevel`.

<a name="entry-csharp-using-system-runtime-serialization-formatters-коли-використовувати"></a>
### Коли використовувати

Трактуйте `TypeFilterLevel` як частину історичних налаштувань форматера під час міграції старих даних.

<a name="entry-csharp-using-system-runtime-serialization-formatters-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Runtime.Serialization.Formatters;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Runtime.Serialization.Formatters.dll`
- Збірка перенаправляє типи до іншої DLL `System.Runtime.Serialization.Formatters.dll`

<a name="entry-csharp-using-system-runtime-serialization-formatters-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Runtime.Serialization.Formatters;

System.Console.WriteLine(typeof(TypeFilterLevel).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-formatters-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.Serialization.Formatters;
using System;

Console.WriteLine(typeof(TypeFilterLevel).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-formatters-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Runtime.Serialization.Formatters](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.formatters?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization-json"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json)

<a name="entry-csharp-using-system-runtime-serialization-json-using-systemruntimeserializationjson"></a>
## `using System.Runtime.Serialization.Json;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-json-призначення"></a>
### Призначення

JSON-серіалізація для коду з контрактами даних.

Основний тип `DataContractJsonSerializer`.

<a name="entry-csharp-using-system-runtime-serialization-json-коли-використовувати"></a>
### Коли використовувати

Використовуйте `DataContractJsonSerializer` для сумісності з клієнтом, що вже очікує JSON, визначений старим контрактом даних.

<a name="entry-csharp-using-system-runtime-serialization-json-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Runtime.Serialization.Json;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.DataContractSerialization.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Json.dll`

<a name="entry-csharp-using-system-runtime-serialization-json-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Runtime.Serialization.Json;

System.Console.WriteLine(typeof(DataContractJsonSerializer).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-json-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.Serialization.Json;
using System;

using var data = new System.IO.MemoryStream();
var serializer = new DataContractJsonSerializer(typeof(int));
serializer.WriteObject(data, 42);
Console.WriteLine(System.Text.Encoding.UTF8.GetString(data.ToArray()));
```

<a name="entry-csharp-using-system-runtime-serialization-json-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Runtime.Serialization.Json](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.json?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization)

<a name="entry-csharp-using-system-runtime-serialization-using-systemruntimeserialization"></a>
## `using System.Runtime.Serialization;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-призначення"></a>
### Призначення

Серіалізація об’єктів за контрактами даних.

Основний тип `DataContractSerializer`.

<a name="entry-csharp-using-system-runtime-serialization-коли-використовувати"></a>
### Коли використовувати

Використовуйте `DataContractSerializer`, коли обидва компоненти вже узгодили XML-контракт і потрібно записати та відновити типізоване значення.

<a name="entry-csharp-using-system-runtime-serialization-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Runtime.Serialization;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`, `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Formatters.dll`, `System.Runtime.Serialization.Primitives.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`, `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Formatters.dll`, `System.Runtime.Serialization.Json.dll`, `System.Runtime.Serialization.Primitives.dll`, `System.Runtime.Serialization.Schema.dll`, `System.Runtime.Serialization.Xml.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-serialization-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Runtime.Serialization;

System.Console.WriteLine(typeof(DataContractSerializer).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.Serialization;
using System;

using var data = new System.IO.MemoryStream();
var serializer = new DataContractSerializer(typeof(int));
serializer.WriteObject(data, 42);
data.Position = 0;
Console.WriteLine(serializer.ReadObject(data));
```

<a name="entry-csharp-using-system-runtime-serialization-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Runtime.Serialization](https://learn.microsoft.com/dotnet/api/system.runtime.serialization?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-versioning"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning)

<a name="entry-csharp-using-system-runtime-versioning-using-systemruntimeversioning"></a>
## `using System.Runtime.Versioning;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-versioning-призначення"></a>
### Призначення

Атрибути цільової платформи та вимог сумісності.

Основний тип `TargetFrameworkAttribute`.

<a name="entry-csharp-using-system-runtime-versioning-коли-використовувати"></a>
### Коли використовувати

Розбирайте рядок через `FrameworkName`, коли інструмент потрібно зіставити з цільовим фреймворком і версією, записаними в метаданих збірки.

<a name="entry-csharp-using-system-runtime-versioning-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Runtime.Versioning;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-versioning-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Runtime.Versioning;

System.Console.WriteLine(typeof(TargetFrameworkAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-versioning-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.Versioning;
using System;

var framework = new FrameworkName(".NETCoreApp,Version=v10.0");
Console.WriteLine(framework.Version.Major);
```

<a name="entry-csharp-using-system-runtime-versioning-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Runtime.Versioning](https://learn.microsoft.com/dotnet/api/system.runtime.versioning?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime)

<a name="entry-csharp-using-system-runtime-using-systemruntime"></a>
## `using System.Runtime;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-призначення"></a>
### Призначення

Характеристики CLR та налаштування збирача сміття.

Основний тип `GCSettings`.

<a name="entry-csharp-using-system-runtime-коли-використовувати"></a>
### Коли використовувати

Виводьте `GCSettings.IsServerGC` у діагностиці продуктивності, коли потрібно звірити фактичний режим збирача сміття процесу зі стендом.

<a name="entry-csharp-using-system-runtime-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Runtime;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Runtime;

System.Console.WriteLine(typeof(GCSettings).Name);
```

<a name="entry-csharp-using-system-runtime-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime;
using System;

Console.WriteLine(GCSettings.IsServerGC);
```

<a name="entry-csharp-using-system-runtime-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Runtime](https://learn.microsoft.com/dotnet/api/system.runtime?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-accesscontrol"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol)

<a name="entry-csharp-using-system-security-accesscontrol-using-systemsecurityaccesscontrol"></a>
## `using System.Security.AccessControl;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-security-accesscontrol-призначення"></a>
### Призначення

Списки доступу Windows, права й правила дозволів.

Основний тип `AccessControlType`.

<a name="entry-csharp-using-system-security-accesscontrol-коли-використовувати"></a>
### Коли використовувати

Використовуйте `AccessControlType` у Windows-правилі доступу, щоб задати дію дозволу або заборони для конкретного облікового запису.

<a name="entry-csharp-using-system-security-accesscontrol-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Security.AccessControl;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `Microsoft.Win32.Registry.dll`, `System.IO.FileSystem.AccessControl.dll`, `System.Security.AccessControl.dll`, `System.Threading.AccessControl.dll`
- Збірка перенаправляє типи до іншої DLL `Microsoft.Win32.Registry.dll`, `System.IO.FileSystem.AccessControl.dll`, `System.Security.AccessControl.dll`, `System.Threading.AccessControl.dll`

<a name="entry-csharp-using-system-security-accesscontrol-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Security.AccessControl;

System.Console.WriteLine(typeof(AccessControlType).Name);
```

<a name="entry-csharp-using-system-security-accesscontrol-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Security.AccessControl;
using System;

var access = AccessControlType.Allow;
Console.WriteLine(access);
```

<a name="entry-csharp-using-system-security-accesscontrol-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Security.AccessControl](https://learn.microsoft.com/dotnet/api/system.security.accesscontrol?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-authentication-extendedprotection"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection)

<a name="entry-csharp-using-system-security-authentication-extendedprotection-using-systemsecurityauthenticationextendedprotection"></a>
## `using System.Security.Authentication.ExtendedProtection;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-security-authentication-extendedprotection-призначення"></a>
### Призначення

Прив’язка каналу й розширені політики автентифікації.

Основний тип `ExtendedProtectionPolicy`.

<a name="entry-csharp-using-system-security-authentication-extendedprotection-коли-використовувати"></a>
### Коли використовувати

Перевіряйте `ExtendedProtectionPolicy` під час обслуговування служби Windows з інтегрованою автентифікацією, якщо потрібно з'ясувати вимоги до прив’язки каналу.

<a name="entry-csharp-using-system-security-authentication-extendedprotection-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Security.Authentication.ExtendedProtection;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.ComponentModel.TypeConverter.dll`, `System.Net.Primitives.dll`, `System.Net.Security.dll`
- Збірка перенаправляє типи до іншої DLL `System.ComponentModel.TypeConverter.dll`, `System.Net.Primitives.dll`, `System.Net.Security.dll`

<a name="entry-csharp-using-system-security-authentication-extendedprotection-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Security.Authentication.ExtendedProtection;

System.Console.WriteLine(typeof(ExtendedProtectionPolicy).Name);
```

<a name="entry-csharp-using-system-security-authentication-extendedprotection-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Security.Authentication.ExtendedProtection;
using System;

var policy = new ExtendedProtectionPolicy(PolicyEnforcement.Never);
Console.WriteLine(policy.PolicyEnforcement);
```

<a name="entry-csharp-using-system-security-authentication-extendedprotection-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Security.Authentication.ExtendedProtection](https://learn.microsoft.com/dotnet/api/system.security.authentication.extendedprotection?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-authentication"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication)

<a name="entry-csharp-using-system-security-authentication-using-systemsecurityauthentication"></a>
## `using System.Security.Authentication;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-security-authentication-призначення"></a>
### Призначення

Винятки автентифікації й позначення протоколів TLS.

Основний тип `SslProtocols`.

<a name="entry-csharp-using-system-security-authentication-коли-використовувати"></a>
### Коли використовувати

Залишайте `SslProtocols.None` у сучасному TLS-клієнті, коли вибір підтримуваної версії TLS має виконувати платформа за системною політикою.

<a name="entry-csharp-using-system-security-authentication-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Security.Authentication;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Net.Primitives.dll`, `System.Net.Security.dll`
- Збірка перенаправляє типи до іншої DLL `System.Net.Primitives.dll`, `System.Net.Security.dll`

<a name="entry-csharp-using-system-security-authentication-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Security.Authentication;

System.Console.WriteLine(typeof(SslProtocols).Name);
```

<a name="entry-csharp-using-system-security-authentication-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Security.Authentication;
using System;

var protocols = SslProtocols.None;
Console.WriteLine(protocols);
```

<a name="entry-csharp-using-system-security-authentication-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Security.Authentication](https://learn.microsoft.com/dotnet/api/system.security.authentication?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-claims"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims)

<a name="entry-csharp-using-system-security-claims-using-systemsecurityclaims"></a>
## `using System.Security.Claims;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-security-claims-призначення"></a>
### Призначення

Твердження, посвідчення й суб’єкти для перевірки доступу.

Основний тип `Claim`.

<a name="entry-csharp-using-system-security-claims-коли-використовувати"></a>
### Коли використовувати

Після успішної перевірки особи використовуйте `Claim` і `ClaimsIdentity` для представлення підтвердженого імені або іншої ознаки користувача.

<a name="entry-csharp-using-system-security-claims-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Security.Claims;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Security.Claims.dll`
- Збірка перенаправляє типи до іншої DLL `System.Security.Claims.dll`

<a name="entry-csharp-using-system-security-claims-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Security.Claims;

System.Console.WriteLine(typeof(Claim).Name);
```

<a name="entry-csharp-using-system-security-claims-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Security.Claims;
using System;

var identity = new ClaimsIdentity(new[] { new Claim(ClaimTypes.Name, "Example") }, "Demo");
Console.WriteLine(identity.Name);
```

<a name="entry-csharp-using-system-security-claims-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Security.Claims](https://learn.microsoft.com/dotnet/api/system.security.claims?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-cryptography-pkcs"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs)

<a name="entry-csharp-using-system-security-cryptography-pkcs-using-systemsecuritycryptographypkcs"></a>
## `using System.Security.Cryptography.Pkcs;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-security-cryptography-pkcs-призначення"></a>
### Призначення

Підписані й зашифровані контейнери CMS/PKCS #7.

Основний тип `SignedCms`.

<a name="entry-csharp-using-system-security-cryptography-pkcs-коли-використовувати"></a>
### Коли використовувати

Використовуйте `SignedCms`, коли інтеграція обмінюється контейнерами CMS або PKCS#7 і потрібно перевірити підпис над отриманим вмістом.

<a name="entry-csharp-using-system-security-cryptography-pkcs-підключення-в-рушії"></a>
### Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.Security.Cryptography.Pkcs;`
- Збірки `System.Security.Cryptography.Pkcs.dll`
- Збірка перенаправляє типи до іншої DLL `System.Security.Cryptography.Pkcs.dll`

<a name="entry-csharp-using-system-security-cryptography-pkcs-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.Security.Cryptography.Pkcs;

System.Console.WriteLine(typeof(SignedCms).Name);
```

<a name="entry-csharp-using-system-security-cryptography-pkcs-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Security.Cryptography.Pkcs;
using System;

var cms = new SignedCms(new ContentInfo("sample"u8.ToArray()));
Console.WriteLine(cms.ContentInfo.Content.Length);
```

<a name="entry-csharp-using-system-security-cryptography-pkcs-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Security.Cryptography.Pkcs](https://learn.microsoft.com/dotnet/api/system.security.cryptography.pkcs?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-cryptography-x509certificates"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates)

<a name="entry-csharp-using-system-security-cryptography-x509certificates-using-systemsecuritycryptographyx509certificates"></a>
## `using System.Security.Cryptography.X509Certificates;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-security-cryptography-x509certificates-призначення"></a>
### Призначення

Сертифікати X.509, запити й ланцюжки довіри.

Основний тип `X509Certificate2`.

<a name="entry-csharp-using-system-security-cryptography-x509certificates-коли-використовувати"></a>
### Коли використовувати

Використовуйте `X500DistinguishedName`, коли треба представити або переглянути ім’я суб’єкта X.509 перед перевіркою самого сертифіката.

<a name="entry-csharp-using-system-security-cryptography-x509certificates-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Security.Cryptography.X509Certificates;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Security.Cryptography.dll`
- Збірка перенаправляє типи до іншої DLL `System.Security.Cryptography.dll`, `System.Windows.Extensions.dll`

<a name="entry-csharp-using-system-security-cryptography-x509certificates-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Security.Cryptography.X509Certificates;

System.Console.WriteLine(typeof(X509Certificate2).Name);
```

<a name="entry-csharp-using-system-security-cryptography-x509certificates-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Security.Cryptography.X509Certificates;
using System;

var subject = new X500DistinguishedName("CN=Example");
Console.WriteLine(subject.Name);
```

<a name="entry-csharp-using-system-security-cryptography-x509certificates-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Security.Cryptography.X509Certificates](https://learn.microsoft.com/dotnet/api/system.security.cryptography.x509certificates?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-cryptography-xml"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml)

<a name="entry-csharp-using-system-security-cryptography-xml-using-systemsecuritycryptographyxml"></a>
## `using System.Security.Cryptography.Xml;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-security-cryptography-xml-призначення"></a>
### Призначення

Формати підпису й шифрування XML-документів.

Основний тип `SignedXml`.

<a name="entry-csharp-using-system-security-cryptography-xml-коли-використовувати"></a>
### Коли використовувати

Створюйте `Reference` з ідентифікатором елемента, коли наявний XML-підпис має покривати визначену частину документа.

<a name="entry-csharp-using-system-security-cryptography-xml-підключення-в-рушії"></a>
### Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.Security.Cryptography.Xml;`
- Збірки `System.Security.Cryptography.Xml.dll`
- Збірка перенаправляє типи до іншої DLL `System.Security.Cryptography.Pkcs.dll`, `System.Security.Cryptography.Xml.dll`

<a name="entry-csharp-using-system-security-cryptography-xml-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.Security.Cryptography.Xml;

System.Console.WriteLine(typeof(SignedXml).Name);
```

<a name="entry-csharp-using-system-security-cryptography-xml-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Security.Cryptography.Xml;
using System;

var reference = new System.Security.Cryptography.Xml.Reference("#message");
Console.WriteLine(reference.Uri);
```

<a name="entry-csharp-using-system-security-cryptography-xml-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Security.Cryptography.Xml](https://learn.microsoft.com/dotnet/api/system.security.cryptography.xml?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-cryptography"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography)

<a name="entry-csharp-using-system-security-cryptography-using-systemsecuritycryptography"></a>
## `using System.Security.Cryptography;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-security-cryptography-призначення"></a>
### Призначення

Хешування, криптографічна випадковість і примітиви шифрування.

Основний тип `SHA256`.

<a name="entry-csharp-using-system-security-cryptography-коли-використовувати"></a>
### Коли використовувати

Використовуйте `SHA256.HashData`, коли потрібно отримати контрольний відбиток байтів і порівняти його з очікуваним значенням із довіреного джерела.

<a name="entry-csharp-using-system-security-cryptography-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Security.Cryptography;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`, `System.Security.Cryptography.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Cryptography.Pkcs.dll`, `System.Security.Cryptography.ProtectedData.dll`, `System.Security.Cryptography.dll`

<a name="entry-csharp-using-system-security-cryptography-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Security.Cryptography;

System.Console.WriteLine(typeof(SHA256).Name);
```

<a name="entry-csharp-using-system-security-cryptography-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Security.Cryptography;
using System;

byte[] digest = SHA256.HashData("sample"u8);
Console.WriteLine(Convert.ToHexString(digest));
```

<a name="entry-csharp-using-system-security-cryptography-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Security.Cryptography](https://learn.microsoft.com/dotnet/api/system.security.cryptography?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-permissions"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions)

<a name="entry-csharp-using-system-security-permissions-using-systemsecuritypermissions"></a>
## `using System.Security.Permissions;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-security-permissions-призначення"></a>
### Призначення

Атрибути старої системи Code Access Security.

Основний тип `SecurityPermissionAttribute`.

<a name="entry-csharp-using-system-security-permissions-коли-використовувати"></a>
### Коли використовувати

Шукайте `SecurityPermissionAttribute` під час перенесення .NET Framework, щоб знайти код, який покладався на старі дозволи Code Access Security.

<a name="entry-csharp-using-system-security-permissions-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Security.Permissions;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-security-permissions-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Security.Permissions;

System.Console.WriteLine(typeof(SecurityPermissionAttribute).Name);
```

<a name="entry-csharp-using-system-security-permissions-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Security.Permissions;
using System;

#pragma warning disable SYSLIB0003
Console.WriteLine(typeof(SecurityPermissionAttribute).Name);
#pragma warning restore SYSLIB0003
```

<a name="entry-csharp-using-system-security-permissions-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Security.Permissions](https://learn.microsoft.com/dotnet/api/system.security.permissions?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-policy"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy)

<a name="entry-csharp-using-system-security-policy-using-systemsecuritypolicy"></a>
## `using System.Security.Policy;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-security-policy-призначення"></a>
### Призначення

Історичні об’єкти свідчень для політик довіри .NET Framework.

Основний тип `Evidence`.

<a name="entry-csharp-using-system-security-policy-коли-використовувати"></a>
### Коли використовувати

Перевіряйте `Evidence` під час аудиту старого механізму Code Access Security, зокрема там, де політика залежала від походження збірки.

<a name="entry-csharp-using-system-security-policy-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Security.Policy;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Security.AccessControl.dll`
- Збірка перенаправляє типи до іншої DLL `System.Security.AccessControl.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-security-policy-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Security.Policy;

System.Console.WriteLine(typeof(Evidence).Name);
```

<a name="entry-csharp-using-system-security-policy-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Security.Policy;
using System;

Console.WriteLine(typeof(Evidence).Name);
```

<a name="entry-csharp-using-system-security-policy-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Security.Policy](https://learn.microsoft.com/dotnet/api/system.security.policy?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-principal"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal)

<a name="entry-csharp-using-system-security-principal-using-systemsecurityprincipal"></a>
## `using System.Security.Principal;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-security-principal-призначення"></a>
### Призначення

Посвідчення, імена й належність до ролей.

Основний тип `GenericPrincipal`.

<a name="entry-csharp-using-system-security-principal-коли-використовувати"></a>
### Коли використовувати

Використовуйте `GenericPrincipal.IsInRole`, коли підсистемі авторизації вже передали перевірену ідентичність і перелік ролей для перевірки доступу.

<a name="entry-csharp-using-system-security-principal-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Security.Principal;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`, `System.Security.Claims.dll`, `System.Security.Principal.Windows.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Claims.dll`, `System.Security.Principal.Windows.dll`

<a name="entry-csharp-using-system-security-principal-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Security.Principal;

System.Console.WriteLine(typeof(GenericPrincipal).Name);
```

<a name="entry-csharp-using-system-security-principal-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Security.Principal;
using System;

var principal = new GenericPrincipal(new GenericIdentity("Example"), new[] { "Reader" });
Console.WriteLine(principal.IsInRole("Reader"));
```

<a name="entry-csharp-using-system-security-principal-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Security.Principal](https://learn.microsoft.com/dotnet/api/system.security.principal?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security)

<a name="entry-csharp-using-system-security-using-systemsecurity"></a>
## `using System.Security;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-security-призначення"></a>
### Призначення

Винятки безпеки та історичні контракти довіри.

Основний тип `SecurityException`.

<a name="entry-csharp-using-system-security-коли-використовувати"></a>
### Коли використовувати

Перехоплюйте `SecurityException`, коли бібліотека повідомляє про заборонений доступ і застосунок має показати зрозумілу помилку або записати її в журнал.

<a name="entry-csharp-using-system-security-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Security;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-security-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Security;

System.Console.WriteLine(typeof(SecurityException).Name);
```

<a name="entry-csharp-using-system-security-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Security;
using System;

var error = new SecurityException("Example access refusal");
Console.WriteLine(error.Message);
```

<a name="entry-csharp-using-system-security-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Security](https://learn.microsoft.com/dotnet/api/system.security?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-servicemodel-syndication"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-servicemodel-syndication) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication)

<a name="entry-csharp-using-system-servicemodel-syndication-using-systemservicemodelsyndication"></a>
## `using System.ServiceModel.Syndication;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-servicemodel-syndication-призначення"></a>
### Призначення

Стрічки RSS та Atom, записи й їхні метадані.

Основний тип `SyndicationFeed`.

<a name="entry-csharp-using-system-servicemodel-syndication-коли-використовувати"></a>
### Коли використовувати

Створіть `SyndicationFeed`, коли застосунку треба підготувати назву, опис і елементи стрічки оновлень для запису у форматі RSS або Atom.

<a name="entry-csharp-using-system-servicemodel-syndication-підключення-в-рушії"></a>
### Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.ServiceModel.Syndication;`
- Збірки `System.ServiceModel.Syndication.dll`
- Збірка перенаправляє типи до іншої DLL `System.ServiceModel.Syndication.dll`

<a name="entry-csharp-using-system-servicemodel-syndication-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.ServiceModel.Syndication;

System.Console.WriteLine(typeof(SyndicationFeed).Name);
```

<a name="entry-csharp-using-system-servicemodel-syndication-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.ServiceModel.Syndication;
using System;

var feed = new SyndicationFeed("Updates", "Example feed", new Uri("https://example.invalid/"));
Console.WriteLine(feed.Title.Text);
```

<a name="entry-csharp-using-system-servicemodel-syndication-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.ServiceModel.Syndication](https://learn.microsoft.com/dotnet/api/system.servicemodel.syndication?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-serviceprocess"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-serviceprocess) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess)

<a name="entry-csharp-using-system-serviceprocess-using-systemserviceprocess"></a>
## `using System.ServiceProcess;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-serviceprocess-призначення"></a>
### Призначення

Відомості про служби Windows та керування ними.

Основний тип `ServiceController`.

<a name="entry-csharp-using-system-serviceprocess-коли-використовувати"></a>
### Коли використовувати

Використовуйте `ServiceController` у Windows, коли адміністративний інструмент має знайти конкретну службу за її системним ім’ям.

<a name="entry-csharp-using-system-serviceprocess-підключення-в-рушії"></a>
### Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.ServiceProcess;`
- Збірки `System.ServiceProcess.ServiceController.dll`
- Збірка перенаправляє типи до іншої DLL `System.Security.Permissions.dll`, `System.ServiceProcess.ServiceController.dll`

<a name="entry-csharp-using-system-serviceprocess-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.ServiceProcess;

System.Console.WriteLine(typeof(ServiceController).Name);
```

<a name="entry-csharp-using-system-serviceprocess-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.ServiceProcess;
using System;

using var service = new ServiceController("ExampleService");
Console.WriteLine(service.ServiceName);
```

<a name="entry-csharp-using-system-serviceprocess-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.ServiceProcess](https://learn.microsoft.com/dotnet/api/system.serviceprocess?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


