[Українська](CSharp-Using-System-Formats-Tar) · [Русский](RU-CSharp-Using-System-Formats-Tar) · [English](EN-CSharp-Using-System-Formats-Tar) · [Deutsch](DE-CSharp-Using-System-Formats-Tar) · [Français](FR-CSharp-Using-System-Formats-Tar) · [Italiano](IT-CSharp-Using-System-Formats-Tar) · [Español](ES-CSharp-Using-System-Formats-Tar) · [繁體中文](ZH-TW-CSharp-Using-System-Formats-Tar) · [日本語](JA-CSharp-Using-System-Formats-Tar) · [한국어](KO-CSharp-Using-System-Formats-Tar)

# `using System.Formats.Tar;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

讀取與寫入 TAR 封存檔的標頭及項目資料。

代表型別 `TarWriter`.

## 何時使用

將位元組交給儲存或傳輸流程前，先在記憶體中建立小型封存檔。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Formats.Tar;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Formats.Tar.dll`

## 簡短範例 · .cs

```csharp
using System.Formats.Tar;

System.Console.WriteLine(typeof(TarWriter).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.Formats.Tar;

using var archive = new System.IO.MemoryStream();
using var data = new System.IO.MemoryStream("42"u8.ToArray());
using (var writer = new TarWriter(archive, leaveOpen: true))
    writer.WriteEntry(new PaxTarEntry(TarEntryType.RegularFile, "count.txt") { DataStream = data });
archive.Position = 0;
using var reader = new TarReader(archive);
Console.WriteLine(reader.GetNextEntry()!.Name);
```

## 相關主題

- [Microsoft Learn · System.Formats.Tar](https://learn.microsoft.com/dotnet/api/system.formats.tar?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.formats.tar?view=net-10.0`
