[Українська](CSharp-Using-System-Runtime-Serialization-DataContracts) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-DataContracts) · [English](EN-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Français](FR-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Español](ES-CSharp-Using-System-Runtime-Serialization-DataContracts) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-DataContracts) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-DataContracts) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-DataContracts)

# `using System.Runtime.Serialization.DataContracts;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

包含資料合約中繼資料的基礎設施。

代表型別 `DataContract`.

## 何時使用

診斷序列化程式實作，或組件與合約表示的相容性時，可檢查 `DataContract` 型別。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.Serialization.DataContracts;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.DataContractSerialization.dll`
- 組件將型別轉送到另一個 DLL `System.Private.DataContractSerialization.dll`

## 簡短範例 · .cs

```csharp
using System.Runtime.Serialization.DataContracts;

System.Console.WriteLine(typeof(DataContract).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.Serialization.DataContracts;
using System;

Console.WriteLine(typeof(DataContract).FullName);
```

## 相關主題

- [Microsoft Learn · System.Runtime.Serialization.DataContracts](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.datacontracts?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
