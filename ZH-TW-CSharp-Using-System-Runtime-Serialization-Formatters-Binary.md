[Українська](CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [English](EN-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Français](FR-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Español](ES-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-Formatters-Binary)

# `using System.Runtime.Serialization.Formatters.Binary;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

指出供移轉作業辨識的已淘汰 BinaryFormatter API。

代表型別 `BinaryFormatter`.

## 何時使用

移轉舊格式時，可先找出 `BinaryFormatter` 參照，再規劃改用具有明確結構描述的受支援格式。

在 .NET 10 上，BinaryFormatter 內建的序列化方法會擲出 PlatformNotSupportedException。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.Serialization.Formatters.Binary;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Runtime.Serialization.Formatters.dll`
- 組件將型別轉送到另一個 DLL `System.Runtime.Serialization.Formatters.dll`

## 簡短範例 · .cs

```csharp
using System.Runtime.Serialization.Formatters.Binary;

#pragma warning disable SYSLIB0011
System.Console.WriteLine(typeof(BinaryFormatter).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.Serialization.Formatters.Binary;
using System;

#pragma warning disable SYSLIB0011
Console.WriteLine(typeof(BinaryFormatter).Name);
#pragma warning restore SYSLIB0011
```

## 相關主題

- [Microsoft Learn · BinaryFormatter](https://learn.microsoft.com/dotnet/standard/serialization/binaryformatter-migration-guide)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
