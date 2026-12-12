[Українська](CSharp-Using-System-Reflection-PortableExecutable) · [Русский](RU-CSharp-Using-System-Reflection-PortableExecutable) · [English](EN-CSharp-Using-System-Reflection-PortableExecutable) · [Deutsch](DE-CSharp-Using-System-Reflection-PortableExecutable) · [Français](FR-CSharp-Using-System-Reflection-PortableExecutable) · [Italiano](IT-CSharp-Using-System-Reflection-PortableExecutable) · [Español](ES-CSharp-Using-System-Reflection-PortableExecutable) · [繁體中文](ZH-TW-CSharp-Using-System-Reflection-PortableExecutable) · [日本語](JA-CSharp-Using-System-Reflection-PortableExecutable) · [한국어](KO-CSharp-Using-System-Reflection-PortableExecutable)

# `using System.Reflection.PortableExecutable;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

檢查可執行檔和 DLL 的 PE 與 CLR 標頭。

代表型別 `PEReader`.

## 何時使用

檢查磁碟上 DLL 的中繼資料表格前，可先用 `PEReader.HasMetadata` 確認是否含有 .NET 中繼資料。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Reflection.PortableExecutable;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Reflection.Metadata.dll`

## 簡短範例 · .cs

```csharp
using System.Reflection.PortableExecutable;

System.Console.WriteLine(typeof(PEReader).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Reflection.PortableExecutable;
using System;

using var file = System.IO.File.OpenRead(typeof(object).Assembly.Location);
using var pe = new PEReader(file);
Console.WriteLine(pe.HasMetadata);
```

## 相關主題

- [Microsoft Learn · System.Reflection.PortableExecutable](https://learn.microsoft.com/dotnet/api/system.reflection.portableexecutable?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
