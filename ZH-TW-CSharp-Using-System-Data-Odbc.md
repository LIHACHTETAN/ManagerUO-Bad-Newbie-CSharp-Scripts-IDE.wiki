[Українська](CSharp-Using-System-Data-Odbc) · [Русский](RU-CSharp-Using-System-Data-Odbc) · [English](EN-CSharp-Using-System-Data-Odbc) · [Deutsch](DE-CSharp-Using-System-Data-Odbc) · [Français](FR-CSharp-Using-System-Data-Odbc) · [Italiano](IT-CSharp-Using-System-Data-Odbc) · [Español](ES-CSharp-Using-System-Data-Odbc) · [繁體中文](ZH-TW-CSharp-Using-System-Data-Odbc) · [日本語](JA-CSharp-Using-System-Data-Odbc) · [한국어](KO-CSharp-Using-System-Data-Odbc)

# `using System.Data.Odbc;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

供透過 ODBC 設定之資料來源使用的 ADO.NET 提供者。

代表型別 `OdbcParameter`.

## 何時使用

在具備 ODBC 套件與適合之作業系統驅動程式的應用程式中使用具型別的參數。

## 引擎中的可用性

- 需要額外的組件參考 `using System.Data.Odbc;`
- 組件 `System.Data.Odbc.dll`
- 組件將型別轉送到另一個 DLL `System.Data.Odbc.dll`, `System.Security.Permissions.dll`

## 簡短範例 · .cs

發行套件中的外部組件範例需要額外的相依性。

```csharp
using System.Data.Odbc;

System.Console.WriteLine(typeof(OdbcParameter).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.Data.Odbc;

var quantity = new OdbcParameter("quantity", OdbcType.Int) { Value = 42 };
Console.WriteLine(quantity.OdbcType);
```

## 相關主題

- [Microsoft Learn · System.Data.Odbc](https://learn.microsoft.com/dotnet/api/system.data.odbc?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.odbc?view=dotnet-plat-ext-10.0`
