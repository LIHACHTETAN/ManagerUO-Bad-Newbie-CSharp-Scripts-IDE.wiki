[Українська](CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [Русский](RU-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [English](EN-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [Deutsch](DE-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [Français](FR-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [Italiano](IT-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [Español](ES-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [繁體中文](ZH-TW-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [日本語](JA-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [한국어](KO-CSharp-Using-System-ComponentModel-DataAnnotations-Schema)

# `using System.ComponentModel.DataAnnotations.Schema;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

將模型成員對應至資料庫結構描述名稱和資料行的中繼資料。

代表型別 `ColumnAttribute`.

## 何時使用

關聯式對應工具支援這些屬性時，用來宣告既有資料行名稱。

## 引擎中的可用性

- 明確匯入指示詞 `using System.ComponentModel.DataAnnotations.Schema;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.ComponentModel.Annotations.dll`
- 組件將型別轉送到另一個 DLL `System.ComponentModel.Annotations.dll`

## 簡短範例 · .cs

```csharp
using System.ComponentModel.DataAnnotations.Schema;

System.Console.WriteLine(typeof(ColumnAttribute).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.ComponentModel.DataAnnotations.Schema;

var mapping = new ColumnAttribute("quantity");
Console.WriteLine(mapping.Name);
```

## 相關主題

- [Microsoft Learn · System.ComponentModel.DataAnnotations.Schema](https://learn.microsoft.com/dotnet/api/system.componentmodel.dataannotations.schema?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.schema?view=net-10.0`
