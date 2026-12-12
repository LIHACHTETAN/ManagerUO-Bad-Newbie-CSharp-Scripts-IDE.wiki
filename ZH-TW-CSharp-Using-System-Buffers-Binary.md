[Українська](CSharp-Using-System-Buffers-Binary) · [Русский](RU-CSharp-Using-System-Buffers-Binary) · [English](EN-CSharp-Using-System-Buffers-Binary) · [Deutsch](DE-CSharp-Using-System-Buffers-Binary) · [Français](FR-CSharp-Using-System-Buffers-Binary) · [Italiano](IT-CSharp-Using-System-Buffers-Binary) · [Español](ES-CSharp-Using-System-Buffers-Binary) · [繁體中文](ZH-TW-CSharp-Using-System-Buffers-Binary) · [日本語](JA-CSharp-Using-System-Buffers-Binary) · [한국어](KO-CSharp-Using-System-Buffers-Binary)

# `using System.Buffers.Binary;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

以指定的位元組順序讀寫基本值。

代表型別 `BinaryPrimitives`.

## 何時使用

依檔案格式定義的位元組順序解析標頭欄位。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Buffers.Binary;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Memory.dll`, `System.Private.CoreLib.dll`

## 簡短範例 · .cs

```csharp
using System.Buffers.Binary;

System.Console.WriteLine(typeof(BinaryPrimitives).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.Buffers.Binary;

byte[] field = [0x01, 0x2C];
Console.WriteLine(BinaryPrimitives.ReadUInt16BigEndian(field));
```

## 相關主題

- [Microsoft Learn · System.Buffers.Binary](https://learn.microsoft.com/dotnet/api/system.buffers.binary?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers.binary?view=net-10.0`
