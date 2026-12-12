[Українська](CSharp-Using-System-Data-Common) · [Русский](RU-CSharp-Using-System-Data-Common) · [English](EN-CSharp-Using-System-Data-Common) · [Deutsch](DE-CSharp-Using-System-Data-Common) · [Français](FR-CSharp-Using-System-Data-Common) · [Italiano](IT-CSharp-Using-System-Data-Common) · [Español](ES-CSharp-Using-System-Data-Common) · [繁體中文](ZH-TW-CSharp-Using-System-Data-Common) · [日本語](JA-CSharp-Using-System-Data-Common) · [한국어](KO-CSharp-Using-System-Data-Common)

# `using System.Data.Common;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

與提供者無關的 ADO.NET 基底類別與輔助型別。

代表型別 `DbConnectionStringBuilder`.

## 何時使用

透過建構工具建立具名稱的連線選項。範例僅處理設定。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Data.Common;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Data.Common.dll`
- 組件將型別轉送到另一個 DLL `System.Data.Common.dll`, `System.Security.Permissions.dll`

## 簡短範例 · .cs

```csharp
using System.Data.Common;

System.Console.WriteLine(typeof(DbConnectionStringBuilder).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.Data.Common;

var options = new DbConnectionStringBuilder { ["Application Name"] = "Loot report" };
Console.WriteLine(options.ConnectionString);
```

## 相關主題

- [Microsoft Learn · System.Data.Common](https://learn.microsoft.com/dotnet/api/system.data.common?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.common?view=net-10.0`
