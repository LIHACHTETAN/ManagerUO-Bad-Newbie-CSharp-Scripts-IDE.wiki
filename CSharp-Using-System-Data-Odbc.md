[Українська](CSharp-Using-System-Data-Odbc) · [Русский](RU-CSharp-Using-System-Data-Odbc) · [English](EN-CSharp-Using-System-Data-Odbc) · [Deutsch](DE-CSharp-Using-System-Data-Odbc) · [Français](FR-CSharp-Using-System-Data-Odbc) · [Italiano](IT-CSharp-Using-System-Data-Odbc) · [Español](ES-CSharp-Using-System-Data-Odbc) · [繁體中文](ZH-TW-CSharp-Using-System-Data-Odbc) · [日本語](JA-CSharp-Using-System-Data-Odbc) · [한국어](KO-CSharp-Using-System-Data-Odbc)

# `using System.Data.Odbc;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Провайдер ADO.NET для джерел даних, налаштованих через ODBC.

Основний тип `OdbcParameter`.

## Коли використовувати

Типізований параметр у застосунку з пакетом ODBC і належним драйвером операційної системи.

## Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.Data.Odbc;`
- Збірки `System.Data.Odbc.dll`
- Збірка перенаправляє типи до іншої DLL `System.Data.Odbc.dll`, `System.Security.Permissions.dll`

## Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.Data.Odbc;

System.Console.WriteLine(typeof(OdbcParameter).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Data.Odbc;

var quantity = new OdbcParameter("quantity", OdbcType.Int) { Value = 42 };
Console.WriteLine(quantity.OdbcType);
```

## Дивіться також

- [Microsoft Learn · System.Data.Odbc](https://learn.microsoft.com/dotnet/api/system.data.odbc?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.odbc?view=dotnet-plat-ext-10.0`
