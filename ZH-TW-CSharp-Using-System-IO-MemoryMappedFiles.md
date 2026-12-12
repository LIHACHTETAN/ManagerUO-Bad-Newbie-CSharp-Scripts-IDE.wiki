[Українська](CSharp-Using-System-IO-MemoryMappedFiles) · [Русский](RU-CSharp-Using-System-IO-MemoryMappedFiles) · [English](EN-CSharp-Using-System-IO-MemoryMappedFiles) · [Deutsch](DE-CSharp-Using-System-IO-MemoryMappedFiles) · [Français](FR-CSharp-Using-System-IO-MemoryMappedFiles) · [Italiano](IT-CSharp-Using-System-IO-MemoryMappedFiles) · [Español](ES-CSharp-Using-System-IO-MemoryMappedFiles) · [繁體中文](ZH-TW-CSharp-Using-System-IO-MemoryMappedFiles) · [日本語](JA-CSharp-Using-System-IO-MemoryMappedFiles) · [한국어](KO-CSharp-Using-System-IO-MemoryMappedFiles)

# `using System.IO.MemoryMappedFiles;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

將區域對應至記憶體，依位移存取二進位資料。

代表型別 `MemoryMappedFile`.

## 何時使用

需要重複存取二進位資料中位移已知的欄位時，可使用對應檢視並確認所需範圍在檢視內。

## 引擎中的可用性

- 明確匯入指示詞 `using System.IO.MemoryMappedFiles;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.IO.MemoryMappedFiles.dll`
- 組件將型別轉送到另一個 DLL `System.IO.MemoryMappedFiles.dll`

## 簡短範例 · .cs

```csharp
using System.IO.MemoryMappedFiles;

System.Console.WriteLine(typeof(MemoryMappedFile).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.IO.MemoryMappedFiles;
using System;

using var map = MemoryMappedFile.CreateNew(null, 64);
using var view = map.CreateViewAccessor();
view.Write(0, 42);
Console.WriteLine(view.ReadInt32(0));
```

## 相關主題

- [Microsoft Learn · System.IO.MemoryMappedFiles](https://learn.microsoft.com/dotnet/api/system.io.memorymappedfiles?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
