[Українська](CSharp-Using-System-Runtime-Serialization) · [Русский](RU-CSharp-Using-System-Runtime-Serialization) · [English](EN-CSharp-Using-System-Runtime-Serialization) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization) · [Français](FR-CSharp-Using-System-Runtime-Serialization) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization) · [Español](ES-CSharp-Using-System-Runtime-Serialization) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization) · [日本語](JA-CSharp-Using-System-Runtime-Serialization) · [한국어](KO-CSharp-Using-System-Runtime-Serialization)

# `using System.Runtime.Serialization;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

依明確的資料合約序列化物件，並支援自訂解析程式。

代表型別 `DataContractSerializer`.

## 何時使用

兩個元件已共用 XML 資料合約，且需要雙向傳遞具型別的值時，可使用 `DataContractSerializer`。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.Serialization;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`, `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Formatters.dll`, `System.Runtime.Serialization.Primitives.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`, `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Formatters.dll`, `System.Runtime.Serialization.Json.dll`, `System.Runtime.Serialization.Primitives.dll`, `System.Runtime.Serialization.Schema.dll`, `System.Runtime.Serialization.Xml.dll`, `System.Runtime.dll`

## 簡短範例 · .cs

```csharp
using System.Runtime.Serialization;

System.Console.WriteLine(typeof(DataContractSerializer).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.Serialization;
using System;

using var data = new System.IO.MemoryStream();
var serializer = new DataContractSerializer(typeof(int));
serializer.WriteObject(data, 42);
data.Position = 0;
Console.WriteLine(serializer.ReadObject(data));
```

## 相關主題

- [Microsoft Learn · System.Runtime.Serialization](https://learn.microsoft.com/dotnet/api/system.runtime.serialization?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
