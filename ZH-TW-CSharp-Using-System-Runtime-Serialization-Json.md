[Українська](CSharp-Using-System-Runtime-Serialization-Json) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-Json) · [English](EN-CSharp-Using-System-Runtime-Serialization-Json) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-Json) · [Français](FR-CSharp-Using-System-Runtime-Serialization-Json) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-Json) · [Español](ES-CSharp-Using-System-Runtime-Serialization-Json) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-Json) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-Json) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-Json)

# `using System.Runtime.Serialization.Json;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

為以資料合約為基礎的程式碼讀寫 JSON。

代表型別 `DataContractJsonSerializer`.

## 何時使用

既有用戶端已依賴此 JSON 資料合約表示時，可使用 `DataContractJsonSerializer` 維持互通。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.Serialization.Json;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.DataContractSerialization.dll`
- 組件將型別轉送到另一個 DLL `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Json.dll`

## 簡短範例 · .cs

```csharp
using System.Runtime.Serialization.Json;

System.Console.WriteLine(typeof(DataContractJsonSerializer).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.Serialization.Json;
using System;

using var data = new System.IO.MemoryStream();
var serializer = new DataContractJsonSerializer(typeof(int));
serializer.WriteObject(data, 42);
Console.WriteLine(System.Text.Encoding.UTF8.GetString(data.ToArray()));
```

## 相關主題

- [Microsoft Learn · System.Runtime.Serialization.Json](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.json?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
