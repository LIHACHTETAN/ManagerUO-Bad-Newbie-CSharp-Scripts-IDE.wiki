[Українська](CSharp-Using-System-Data) · [Русский](RU-CSharp-Using-System-Data) · [English](EN-CSharp-Using-System-Data) · [Deutsch](DE-CSharp-Using-System-Data) · [Français](FR-CSharp-Using-System-Data) · [Italiano](IT-CSharp-Using-System-Data) · [Español](ES-CSharp-Using-System-Data) · [繁體中文](ZH-TW-CSharp-Using-System-Data) · [日本語](JA-CSharp-Using-System-Data) · [한국어](KO-CSharp-Using-System-Data)

# `using System.Data;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

記憶體內關聯式資料表、資料集及相關列舉型別。

代表型別 `DataTable`.

## 何時使用

工具準備報告或匯出時，用來收集表格式結果。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Data;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Data.Common.dll`
- 組件將型別轉送到另一個 DLL `System.Data.Common.dll`, `System.Data.SqlClient.dll`

## 簡短範例 · .cs

```csharp
using System.Data;

System.Console.WriteLine(typeof(DataTable).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.Data;

using var table = new DataTable("Loot");
table.Columns.Add("Quantity", typeof(int));
table.Rows.Add(42);
Console.WriteLine(table.Rows.Count);
```

## 相關主題

- [Microsoft Learn · System.Data](https://learn.microsoft.com/dotnet/api/system.data?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data?view=net-10.0`
