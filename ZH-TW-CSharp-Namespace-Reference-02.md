# C# 命名空間 2

<a name="entry-csharp-using-system-drawing"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing)

<a name="entry-csharp-using-system-drawing-using-systemdrawing"></a>
## `using System.Drawing;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-用途"></a>
### 用途

二維幾何與色彩。範例使用可攜式基本型別。

代表型別 `Rectangle`.

<a name="entry-csharp-using-system-drawing-何時使用"></a>
### 何時使用

繪製或轉交輸入前，判斷某點是否位於介面矩形內。

<a name="entry-csharp-using-system-drawing-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Drawing;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.ComponentModel.TypeConverter.dll`, `System.Drawing.Primitives.dll`
- 組件將型別轉送到另一個 DLL `System.ComponentModel.TypeConverter.dll`, `System.Drawing.Common.dll`, `System.Drawing.Primitives.dll`

<a name="entry-csharp-using-system-drawing-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Drawing;

System.Console.WriteLine(typeof(Rectangle).Name);
```

<a name="entry-csharp-using-system-drawing-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.Drawing;

var journal = new Rectangle(10, 20, 180, 60);
Console.WriteLine(journal.Contains(new Point(30, 35)));
```

<a name="entry-csharp-using-system-drawing-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Drawing](https://learn.microsoft.com/dotnet/api/system.drawing?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing?view=net-10.0`


<a name="entry-csharp-using-system-dynamic"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic)

<a name="entry-csharp-using-system-dynamic-using-systemdynamic"></a>
## `using System.Dynamic;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-dynamic-用途"></a>
### 用途

動態語言繫結的抽象介面與可擴充的物件結構。

代表型別 `ExpandoObject`.

<a name="entry-csharp-using-system-dynamic-何時使用"></a>
### 何時使用

建立暫時物件，由相容性配接器在執行階段填入成員。

<a name="entry-csharp-using-system-dynamic-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Dynamic;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Linq.Expressions.dll`
- 組件將型別轉送到另一個 DLL `System.Linq.Expressions.dll`

<a name="entry-csharp-using-system-dynamic-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Dynamic;

System.Console.WriteLine(typeof(ExpandoObject).Name);
```

<a name="entry-csharp-using-system-dynamic-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.Dynamic;

dynamic row = new ExpandoObject();
row.Quantity = 42;
Console.WriteLine(row.Quantity);
```

<a name="entry-csharp-using-system-dynamic-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Dynamic](https://learn.microsoft.com/dotnet/api/system.dynamic?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.dynamic?view=net-10.0`


<a name="entry-csharp-using-system-formats-asn1"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1)

<a name="entry-csharp-using-system-formats-asn1-using-systemformatsasn1"></a>
## `using System.Formats.Asn1;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-formats-asn1-用途"></a>
### 用途

用於 BER、CER、DER 的 ASN.1 二進位讀取器與寫入器。

代表型別 `AsnReader`.

<a name="entry-csharp-using-system-formats-asn1-何時使用"></a>
### 何時使用

解碼本機憑證或測試資料中的 DER 整數欄位。

<a name="entry-csharp-using-system-formats-asn1-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Formats.Asn1;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Formats.Asn1.dll`

<a name="entry-csharp-using-system-formats-asn1-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Formats.Asn1;

System.Console.WriteLine(typeof(AsnReader).Name);
```

<a name="entry-csharp-using-system-formats-asn1-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.Formats.Asn1;

var reader = new AsnReader(new byte[] { 0x02, 0x01, 0x2A }, AsnEncodingRules.DER);
Console.WriteLine(reader.ReadInteger());
```

<a name="entry-csharp-using-system-formats-asn1-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Formats.Asn1](https://learn.microsoft.com/dotnet/api/system.formats.asn1?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.formats.asn1?view=net-10.0`


<a name="entry-csharp-using-system-formats-tar"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar)

<a name="entry-csharp-using-system-formats-tar-using-systemformatstar"></a>
## `using System.Formats.Tar;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-formats-tar-用途"></a>
### 用途

讀取與寫入 TAR 封存檔的標頭及項目資料。

代表型別 `TarWriter`.

<a name="entry-csharp-using-system-formats-tar-何時使用"></a>
### 何時使用

將位元組交給儲存或傳輸流程前，先在記憶體中建立小型封存檔。

<a name="entry-csharp-using-system-formats-tar-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Formats.Tar;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Formats.Tar.dll`

<a name="entry-csharp-using-system-formats-tar-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Formats.Tar;

System.Console.WriteLine(typeof(TarWriter).Name);
```

<a name="entry-csharp-using-system-formats-tar-實用範例--cs"></a>
### 實用範例 · .cs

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

<a name="entry-csharp-using-system-formats-tar-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Formats.Tar](https://learn.microsoft.com/dotnet/api/system.formats.tar?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.formats.tar?view=net-10.0`


<a name="entry-csharp-using-system-io-compression"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression)

<a name="entry-csharp-using-system-io-compression-using-systemiocompression"></a>
## `using System.IO.Compression;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-compression-用途"></a>
### 用途

壓縮串流並建立或讀取 ZIP 封存。

代表型別 `ZipArchive`.

<a name="entry-csharp-using-system-io-compression-何時使用"></a>
### 何時使用

將多個檔案合併成一份 ZIP 時，以 `ZipArchive.CreateEntry` 為各項目命名，最後釋放封存以完成寫入。

<a name="entry-csharp-using-system-io-compression-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.IO.Compression;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.IO.Compression.Brotli.dll`, `System.IO.Compression.ZipFile.dll`, `System.IO.Compression.dll`
- 組件將型別轉送到另一個 DLL `System.IO.Compression.Brotli.dll`, `System.IO.Compression.ZipFile.dll`, `System.IO.Compression.dll`

<a name="entry-csharp-using-system-io-compression-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.IO.Compression;

System.Console.WriteLine(typeof(ZipArchive).Name);
```

<a name="entry-csharp-using-system-io-compression-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.IO.Compression;
using System;

using var memory = new System.IO.MemoryStream();
using var zip = new ZipArchive(memory, ZipArchiveMode.Create);
Console.WriteLine(zip.CreateEntry("notes.txt").Name);
```

<a name="entry-csharp-using-system-io-compression-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.IO.Compression](https://learn.microsoft.com/dotnet/api/system.io.compression?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-enumeration"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration)

<a name="entry-csharp-using-system-io-enumeration-using-systemioenumeration"></a>
## `using System.IO.Enumeration;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-enumeration-用途"></a>
### 用途

比對檔名模式，並支援自訂目錄列舉。

代表型別 `FileSystemName`.

<a name="entry-csharp-using-system-io-enumeration-何時使用"></a>
### 何時使用

掃描目錄時，以 `FileSystemName.MatchesSimpleExpression` 選出 `.csx` 檔名，再依專案規則決定是否區分大小寫。

<a name="entry-csharp-using-system-io-enumeration-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.IO.Enumeration;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-io-enumeration-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.IO.Enumeration;

System.Console.WriteLine(typeof(FileSystemName).Name);
```

<a name="entry-csharp-using-system-io-enumeration-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.IO.Enumeration;
using System;

Console.WriteLine(FileSystemName.MatchesSimpleExpression("*.csx", "demo.csx"));
```

<a name="entry-csharp-using-system-io-enumeration-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.IO.Enumeration](https://learn.microsoft.com/dotnet/api/system.io.enumeration?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-isolatedstorage"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage)

<a name="entry-csharp-using-system-io-isolatedstorage-using-systemioisolatedstorage"></a>
## `using System.IO.IsolatedStorage;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-isolatedstorage-用途"></a>
### 用途

依隔離範圍管理應用程式儲存空間。

代表型別 `IsolatedStorageFile`.

<a name="entry-csharp-using-system-io-isolatedstorage-何時使用"></a>
### 何時使用

若相容性程式碼需要依使用者或組件保留獨立檔案儲存空間，可使用 `IsolatedStorageScope`。

<a name="entry-csharp-using-system-io-isolatedstorage-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.IO.IsolatedStorage;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.IO.IsolatedStorage.dll`
- 組件將型別轉送到另一個 DLL `System.IO.IsolatedStorage.dll`

<a name="entry-csharp-using-system-io-isolatedstorage-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.IO.IsolatedStorage;

System.Console.WriteLine(typeof(IsolatedStorageFile).Name);
```

<a name="entry-csharp-using-system-io-isolatedstorage-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.IO.IsolatedStorage;
using System;

var scope = IsolatedStorageScope.User | IsolatedStorageScope.Assembly;
Console.WriteLine(scope.HasFlag(IsolatedStorageScope.User));
```

<a name="entry-csharp-using-system-io-isolatedstorage-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.IO.IsolatedStorage](https://learn.microsoft.com/dotnet/api/system.io.isolatedstorage?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-memorymappedfiles"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles)

<a name="entry-csharp-using-system-io-memorymappedfiles-using-systemiomemorymappedfiles"></a>
## `using System.IO.MemoryMappedFiles;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-memorymappedfiles-用途"></a>
### 用途

將區域對應至記憶體，依位移存取二進位資料。

代表型別 `MemoryMappedFile`.

<a name="entry-csharp-using-system-io-memorymappedfiles-何時使用"></a>
### 何時使用

需要重複存取二進位資料中位移已知的欄位時，可使用對應檢視並確認所需範圍在檢視內。

<a name="entry-csharp-using-system-io-memorymappedfiles-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.IO.MemoryMappedFiles;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.IO.MemoryMappedFiles.dll`
- 組件將型別轉送到另一個 DLL `System.IO.MemoryMappedFiles.dll`

<a name="entry-csharp-using-system-io-memorymappedfiles-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.IO.MemoryMappedFiles;

System.Console.WriteLine(typeof(MemoryMappedFile).Name);
```

<a name="entry-csharp-using-system-io-memorymappedfiles-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.IO.MemoryMappedFiles;
using System;

using var map = MemoryMappedFile.CreateNew(null, 64);
using var view = map.CreateViewAccessor();
view.Write(0, 42);
Console.WriteLine(view.ReadInt32(0));
```

<a name="entry-csharp-using-system-io-memorymappedfiles-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.IO.MemoryMappedFiles](https://learn.microsoft.com/dotnet/api/system.io.memorymappedfiles?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-packaging"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging)

<a name="entry-csharp-using-system-io-packaging-using-systemiopackaging"></a>
## `using System.IO.Packaging;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-packaging-用途"></a>
### 用途

讀寫由組件部分和關聯性組成的套件，例如 Open XML 容器。

代表型別 `Package`.

<a name="entry-csharp-using-system-io-packaging-何時使用"></a>
### 何時使用

需要尋找或建立 Open XML 文件各部分之間的關聯時，可使用 `Package`。

<a name="entry-csharp-using-system-io-packaging-引擎中的可用性"></a>
### 引擎中的可用性

- 需要額外的組件參考 `using System.IO.Packaging;`
- 組件 `System.IO.Packaging.dll`
- 組件將型別轉送到另一個 DLL `System.IO.Packaging.dll`

<a name="entry-csharp-using-system-io-packaging-簡短範例--cs"></a>
### 簡短範例 · .cs

發行套件中的外部組件範例需要額外的相依性。

```csharp
using System.IO.Packaging;

System.Console.WriteLine(typeof(Package).Name);
```

<a name="entry-csharp-using-system-io-packaging-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.IO.Packaging;
using System;
using System.Linq;

using var contents = new System.IO.MemoryStream();
using var package = Package.Open(contents, System.IO.FileMode.Create);
Console.WriteLine(package.GetParts().Count());
```

<a name="entry-csharp-using-system-io-packaging-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.IO.Packaging](https://learn.microsoft.com/dotnet/api/system.io.packaging?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-pipelines"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines)

<a name="entry-csharp-using-system-io-pipelines-using-systemiopipelines"></a>
## `using System.IO.Pipelines;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-pipelines-用途"></a>
### 用途

連接緩衝位元組序列的生產者與消費者。

代表型別 `Pipe`.

<a name="entry-csharp-using-system-io-pipelines-何時使用"></a>
### 何時使用

若一個元件產生位元組區塊、另一個元件逐次剖析，可使用 `Pipe`，再透過 `AdvanceTo` 標記已處理的位元組。

<a name="entry-csharp-using-system-io-pipelines-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.IO.Pipelines;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.IO.Pipelines.dll`

<a name="entry-csharp-using-system-io-pipelines-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.IO.Pipelines;

System.Console.WriteLine(typeof(Pipe).Name);
```

<a name="entry-csharp-using-system-io-pipelines-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.IO.Pipelines;
using System;

var pipe = new Pipe();
await pipe.Writer.WriteAsync(new byte[] { 1, 2 });
pipe.Writer.Complete();
var result = await pipe.Reader.ReadAsync();
Console.WriteLine(result.Buffer.Length);
pipe.Reader.AdvanceTo(result.Buffer.End);
pipe.Reader.Complete();
```

<a name="entry-csharp-using-system-io-pipelines-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.IO.Pipelines](https://learn.microsoft.com/dotnet/api/system.io.pipelines?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-pipes"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes)

<a name="entry-csharp-using-system-io-pipes-using-systemiopipes"></a>
## `using System.IO.Pipes;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-pipes-用途"></a>
### 用途

提供用於本機處理程序間通訊的匿名管線與具名管線。

代表型別 `NamedPipeClientStream`.

<a name="entry-csharp-using-system-io-pipes-何時使用"></a>
### 何時使用

用戶端處理程序透過約定的管線名稱連線至本機服務時，可使用 `NamedPipeClientStream`。

<a name="entry-csharp-using-system-io-pipes-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.IO.Pipes;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.IO.Pipes.dll`
- 組件將型別轉送到另一個 DLL `System.IO.Pipes.AccessControl.dll`, `System.IO.Pipes.dll`

<a name="entry-csharp-using-system-io-pipes-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.IO.Pipes;

System.Console.WriteLine(typeof(NamedPipeClientStream).Name);
```

<a name="entry-csharp-using-system-io-pipes-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.IO.Pipes;
using System;

using var connection = new NamedPipeClientStream(".", "example-pipe");
Console.WriteLine(connection.IsConnected);
```

<a name="entry-csharp-using-system-io-pipes-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.IO.Pipes](https://learn.microsoft.com/dotnet/api/system.io.pipes?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-ports"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports)

<a name="entry-csharp-using-system-io-ports-using-systemioports"></a>
## `using System.IO.Ports;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-ports-用途"></a>
### 用途

設定透過 COM 連接埠存取序列裝置。

代表型別 `SerialPort`.

<a name="entry-csharp-using-system-io-ports-何時使用"></a>
### 何時使用

使用 `SerialPort` 設定本機序列裝置時，請先依裝置文件核對鮑率、同位檢查及其他設定，再開啟連接埠。

<a name="entry-csharp-using-system-io-ports-引擎中的可用性"></a>
### 引擎中的可用性

- 需要額外的組件參考 `using System.IO.Ports;`
- 組件 `System.IO.Ports.dll`
- 組件將型別轉送到另一個 DLL `System.IO.Ports.dll`

<a name="entry-csharp-using-system-io-ports-簡短範例--cs"></a>
### 簡短範例 · .cs

發行套件中的外部組件範例需要額外的相依性。

```csharp
using System.IO.Ports;

System.Console.WriteLine(typeof(SerialPort).Name);
```

<a name="entry-csharp-using-system-io-ports-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.IO.Ports;
using System;

using var port = new SerialPort("COM1", 9600);
Console.WriteLine(port.BaudRate);
```

<a name="entry-csharp-using-system-io-ports-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.IO.Ports](https://learn.microsoft.com/dotnet/api/system.io.ports?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-linq-expressions-interpreter"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter)

<a name="entry-csharp-using-system-linq-expressions-interpreter-using-systemlinqexpressionsinterpreter"></a>
## `using System.Linq.Expressions.Interpreter;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-linq-expressions-interpreter-用途"></a>
### 用途

包含運算式樹狀結構直譯器的基礎設施。

代表型別 `LightLambda`.

<a name="entry-csharp-using-system-linq-expressions-interpreter-何時使用"></a>
### 何時使用

程式碼產生受限時，可對相容的運算式樹狀結構使用 `Compile(preferInterpretation: true)`，並在目標執行階段驗證行為。

<a name="entry-csharp-using-system-linq-expressions-interpreter-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Linq.Expressions.Interpreter;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Linq.Expressions.dll`

<a name="entry-csharp-using-system-linq-expressions-interpreter-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Linq.Expressions.Interpreter;

System.Console.WriteLine(typeof(LightLambda).Name);
```

<a name="entry-csharp-using-system-linq-expressions-interpreter-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Linq.Expressions.Interpreter;
using System;

System.Linq.Expressions.Expression<Func<int>> expr = () => 6 * 7;
Console.WriteLine(expr.Compile(preferInterpretation: true)());
```

<a name="entry-csharp-using-system-linq-expressions-interpreter-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Linq.Expressions.Interpreter](https://learn.microsoft.com/dotnet/api/system.linq.expressions.interpreter?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-linq-expressions"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions)

<a name="entry-csharp-using-system-linq-expressions-using-systemlinqexpressions"></a>
## `using System.Linq.Expressions;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-linq-expressions-用途"></a>
### 用途

建立可供檢查的運算式樹狀結構，用於查詢或動態規則。

代表型別 `Expression`.

<a name="entry-csharp-using-system-linq-expressions-何時使用"></a>
### 何時使用

查詢產生器需要檢查條件結構，或程式碼要先組合條件再編譯成委派時，可使用 `Expression<Func<…>>`。

<a name="entry-csharp-using-system-linq-expressions-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Linq.Expressions;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Linq.Expressions.dll`
- 組件將型別轉送到另一個 DLL `System.Linq.Expressions.dll`

<a name="entry-csharp-using-system-linq-expressions-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Linq.Expressions;

System.Console.WriteLine(typeof(Expression).Name);
```

<a name="entry-csharp-using-system-linq-expressions-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Linq.Expressions;
using System;

Expression<Func<int, bool>> isHealthy = hp => hp >= 40;
Console.WriteLine(isHealthy.Compile()(55));
```

<a name="entry-csharp-using-system-linq-expressions-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Linq.Expressions](https://learn.microsoft.com/dotnet/api/system.linq.expressions?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-media"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-media)

<a name="entry-csharp-using-system-media-using-systemmedia"></a>
## `using System.Media;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-media-用途"></a>
### 用途

播放 WAV 音訊與 Windows 系統音效。

代表型別 `SoundPlayer`.

<a name="entry-csharp-using-system-media-何時使用"></a>
### 何時使用

若應用程式要在適當時機另外播放簡短的 Windows WAV 通知音，可先設定 `SoundPlayer.SoundLocation`。

<a name="entry-csharp-using-system-media-引擎中的可用性"></a>
### 引擎中的可用性

- 需要額外的組件參考 `using System.Media;`
- 組件 `System.Windows.Extensions.dll`
- 組件將型別轉送到另一個 DLL `System.Windows.Extensions.dll`

<a name="entry-csharp-using-system-media-簡短範例--cs"></a>
### 簡短範例 · .cs

發行套件中的外部組件範例需要額外的相依性。

```csharp
using System.Media;

System.Console.WriteLine(typeof(SoundPlayer).Name);
```

<a name="entry-csharp-using-system-media-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Media;
using System;

using var player = new SoundPlayer("notice.wav");
Console.WriteLine(player.SoundLocation);
```

<a name="entry-csharp-using-system-media-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Media](https://learn.microsoft.com/dotnet/api/system.media?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-cache"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache)

<a name="entry-csharp-using-system-net-cache-using-systemnetcache"></a>
## `using System.Net.Cache;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-cache-用途"></a>
### 用途

包含舊版 WebRequest API 的快取原則。

代表型別 `HttpRequestCachePolicy`.

<a name="entry-csharp-using-system-net-cache-何時使用"></a>
### 何時使用

診斷舊版 `WebRequest` 整合中資源何時重新載入時，可使用 `HttpRequestCachePolicy`。

<a name="entry-csharp-using-system-net-cache-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Net.Cache;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Net.Primitives.dll`, `System.Net.Requests.dll`
- 組件將型別轉送到另一個 DLL `System.Net.Primitives.dll`, `System.Net.Requests.dll`

<a name="entry-csharp-using-system-net-cache-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Net.Cache;

System.Console.WriteLine(typeof(HttpRequestCachePolicy).Name);
```

<a name="entry-csharp-using-system-net-cache-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Net.Cache;
using System;

var policy = new HttpRequestCachePolicy(HttpRequestCacheLevel.Reload);
Console.WriteLine(policy.Level);
```

<a name="entry-csharp-using-system-net-cache-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Net.Cache](https://learn.microsoft.com/dotnet/api/system.net.cache?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-http-headers"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers)

<a name="entry-csharp-using-system-net-http-headers-using-systemnethttpheaders"></a>
## `using System.Net.Http.Headers;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-http-headers-用途"></a>
### 用途

剖析並格式化具型別的 HTTP 標頭。

代表型別 `MediaTypeHeaderValue`.

<a name="entry-csharp-using-system-net-http-headers-何時使用"></a>
### 何時使用

可使用 `MediaTypeHeaderValue` 分別讀取收到的 `Content-Type` 標頭中的媒體類型與字元編碼。

<a name="entry-csharp-using-system-net-http-headers-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Net.Http.Headers;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Net.Http.dll`
- 組件將型別轉送到另一個 DLL `System.Net.Http.dll`

<a name="entry-csharp-using-system-net-http-headers-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Net.Http.Headers;

System.Console.WriteLine(typeof(MediaTypeHeaderValue).Name);
```

<a name="entry-csharp-using-system-net-http-headers-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Net.Http.Headers;
using System;

var type = MediaTypeHeaderValue.Parse("application/json; charset=utf-8");
Console.WriteLine(type.CharSet);
```

<a name="entry-csharp-using-system-net-http-headers-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Net.Http.Headers](https://learn.microsoft.com/dotnet/api/system.net.http.headers?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-http-json"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json)

<a name="entry-csharp-using-system-net-http-json-using-systemnethttpjson"></a>
## `using System.Net.Http.Json;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-http-json-用途"></a>
### 用途

序列化 HTTP 要求本文，並還原序列化 JSON 回應。

代表型別 `JsonContent`.

<a name="entry-csharp-using-system-net-http-json-何時使用"></a>
### 何時使用

可用 `JsonContent.Create` 將具型別的資料轉成 HTTP JSON 本文，並在傳送前檢查結果。

<a name="entry-csharp-using-system-net-http-json-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Net.Http.Json;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Net.Http.Json.dll`

<a name="entry-csharp-using-system-net-http-json-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Net.Http.Json;

System.Console.WriteLine(typeof(JsonContent).Name);
```

<a name="entry-csharp-using-system-net-http-json-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Net.Http.Json;
using System;

using var content = JsonContent.Create(new { Count = 3 });
Console.WriteLine(await content.ReadAsStringAsync());
```

<a name="entry-csharp-using-system-net-http-json-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Net.Http.Json](https://learn.microsoft.com/dotnet/api/system.net.http.json?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-http-metrics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics)

<a name="entry-csharp-using-system-net-http-metrics-using-systemnethttpmetrics"></a>
## `using System.Net.Http.Metrics;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-http-metrics-用途"></a>
### 用途

為 HTTP 用戶端度量附加內容標籤。

代表型別 `HttpMetricsEnrichmentContext`.

<a name="entry-csharp-using-system-net-http-metrics-何時使用"></a>
### 何時使用

可用 `HttpMetricsEnrichmentContext` 為 HTTP 度量加入功能名稱等取值種類較少的標籤。

<a name="entry-csharp-using-system-net-http-metrics-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Net.Http.Metrics;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Net.Http.dll`

<a name="entry-csharp-using-system-net-http-metrics-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Net.Http.Metrics;

System.Console.WriteLine(typeof(HttpMetricsEnrichmentContext).Name);
```

<a name="entry-csharp-using-system-net-http-metrics-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Net.Http.Metrics;
using System;

using var request = new System.Net.Http.HttpRequestMessage();
HttpMetricsEnrichmentContext.AddCallback(request, context => context.AddCustomTag("feature", "example"));
Console.WriteLine("metric callback registered");
```

<a name="entry-csharp-using-system-net-http-metrics-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Net.Http.Metrics](https://learn.microsoft.com/dotnet/api/system.net.http.metrics?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-http"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http)

<a name="entry-csharp-using-system-net-http-using-systemnethttp"></a>
## `using System.Net.Http;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-http-用途"></a>
### 用途

建立 HTTP 要求並讀取回應，支援取消與串流處理。

代表型別 `HttpClient`.

<a name="entry-csharp-using-system-net-http-何時使用"></a>
### 何時使用

要透過重複使用的 `HttpClient` 傳送要求前，可用 `HttpRequestMessage` 指定方法、URL 或標頭。

<a name="entry-csharp-using-system-net-http-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Net.Http;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Net.Http.dll`
- 組件將型別轉送到另一個 DLL `System.Net.Http.dll`

<a name="entry-csharp-using-system-net-http-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Net.Http;

System.Console.WriteLine(typeof(HttpClient).Name);
```

<a name="entry-csharp-using-system-net-http-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Net.Http;
using System;

using var request = new HttpRequestMessage(HttpMethod.Get, "https://example.invalid/status");
Console.WriteLine(request.Method);
```

<a name="entry-csharp-using-system-net-http-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Net.Http](https://learn.microsoft.com/dotnet/api/system.net.http?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-mail"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail)

<a name="entry-csharp-using-system-net-mail-using-systemnetmail"></a>
## `using System.Net.Mail;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-mail-用途"></a>
### 用途

表示電子郵件地址、郵件、附件及舊版 SMTP 傳輸。

代表型別 `MailMessage`.

<a name="entry-csharp-using-system-net-mail-何時使用"></a>
### 何時使用

可用 `MailMessage` 組合收件者、主旨與本文，以便在傳送前預覽通知。

<a name="entry-csharp-using-system-net-mail-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Net.Mail;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Net.Mail.dll`
- 組件將型別轉送到另一個 DLL `System.Net.Mail.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-mail-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Net.Mail;

System.Console.WriteLine(typeof(MailMessage).Name);
```

<a name="entry-csharp-using-system-net-mail-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Net.Mail;
using System;

using var message = new MailMessage("from@example.invalid", "to@example.invalid", "Test", "Preview");
Console.WriteLine(message.Subject);
```

<a name="entry-csharp-using-system-net-mail-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Net.Mail](https://learn.microsoft.com/dotnet/api/system.net.mail?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-mime"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime)

<a name="entry-csharp-using-system-net-mime-using-systemnetmime"></a>
## `using System.Net.Mime;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-mime-用途"></a>
### 用途

描述 MIME 內容類型、附件呈現方式與傳輸編碼。

代表型別 `ContentType`.

<a name="entry-csharp-using-system-net-mime-何時使用"></a>
### 何時使用

可用 `ContentType` 剖析文字附件的 MIME 宣告，並另外保留 `charset` 值。

<a name="entry-csharp-using-system-net-mime-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Net.Mime;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Net.Mail.dll`
- 組件將型別轉送到另一個 DLL `System.Net.Mail.dll`

<a name="entry-csharp-using-system-net-mime-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Net.Mime;

System.Console.WriteLine(typeof(ContentType).Name);
```

<a name="entry-csharp-using-system-net-mime-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Net.Mime;
using System;

var mime = new ContentType("text/plain; charset=utf-8");
Console.WriteLine(mime.MediaType);
```

<a name="entry-csharp-using-system-net-mime-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Net.Mime](https://learn.microsoft.com/dotnet/api/system.net.mime?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-networkinformation"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation)

<a name="entry-csharp-using-system-net-networkinformation-using-systemnetnetworkinformation"></a>
## `using System.Net.NetworkInformation;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-networkinformation-用途"></a>
### 用途

表示網路介面位址並取得本機統計資料。

代表型別 `PhysicalAddress`.

<a name="entry-csharp-using-system-net-networkinformation-何時使用"></a>
### 何時使用

在診斷工具中，可用 `PhysicalAddress.Parse` 驗證已知的 MAC 位址，並檢查結果的位元組長度。

<a name="entry-csharp-using-system-net-networkinformation-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Net.NetworkInformation;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Net.NetworkInformation.dll`, `System.Net.Ping.dll`, `System.Net.Primitives.dll`
- 組件將型別轉送到另一個 DLL `System.Net.NetworkInformation.dll`, `System.Net.Ping.dll`, `System.Net.Primitives.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-networkinformation-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Net.NetworkInformation;

System.Console.WriteLine(typeof(PhysicalAddress).Name);
```

<a name="entry-csharp-using-system-net-networkinformation-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Net.NetworkInformation;
using System;

var local = PhysicalAddress.Parse("02-00-00-00-00-01");
Console.WriteLine(local.GetAddressBytes().Length);
```

<a name="entry-csharp-using-system-net-networkinformation-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Net.NetworkInformation](https://learn.microsoft.com/dotnet/api/system.net.networkinformation?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-peertopeer-collaboration"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration)

<a name="entry-csharp-using-system-net-peertopeer-collaboration-using-systemnetpeertopeercollaboration"></a>
## `using System.Net.PeerToPeer.Collaboration;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-peertopeer-collaboration-用途"></a>
### 用途

包含舊版點對點協作權限。

代表型別 `PeerCollaborationPermission`.

<a name="entry-csharp-using-system-net-peertopeer-collaboration-何時使用"></a>
### 何時使用

稽核舊版 Windows 的對等連絡人和邀請整合時，可查閱 `PeerCollaborationPermission`。

<a name="entry-csharp-using-system-net-peertopeer-collaboration-引擎中的可用性"></a>
### 引擎中的可用性

- 需要額外的組件參考 `using System.Net.PeerToPeer.Collaboration;`
- 組件 `System.Security.Permissions.dll`
- 組件將型別轉送到另一個 DLL `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-peertopeer-collaboration-簡短範例--cs"></a>
### 簡短範例 · .cs

發行套件中的外部組件範例需要額外的相依性。

```csharp
using System.Net.PeerToPeer.Collaboration;

System.Console.WriteLine(typeof(PeerCollaborationPermission).Name);
```

<a name="entry-csharp-using-system-net-peertopeer-collaboration-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Net.PeerToPeer.Collaboration;
using System;

Console.WriteLine(typeof(PeerCollaborationPermission).Name);
```

<a name="entry-csharp-using-system-net-peertopeer-collaboration-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Net.PeerToPeer.Collaboration](https://learn.microsoft.com/dotnet/api/system.net.peertopeer.collaboration?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-peertopeer"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer)

<a name="entry-csharp-using-system-net-peertopeer-using-systemnetpeertopeer"></a>
## `using System.Net.PeerToPeer;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-peertopeer-用途"></a>
### 用途

包含舊版組件使用的已淘汰 PNRP 權限中繼資料。

代表型別 `PnrpPermission`.

<a name="entry-csharp-using-system-net-peertopeer-何時使用"></a>
### 何時使用

移植曾透過 PNRP 登錄對等名稱的 .NET Framework 程式碼時，可查閱 `PnrpScope`。

<a name="entry-csharp-using-system-net-peertopeer-引擎中的可用性"></a>
### 引擎中的可用性

- 需要額外的組件參考 `using System.Net.PeerToPeer;`
- 組件 `System.Security.Permissions.dll`
- 組件將型別轉送到另一個 DLL `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-peertopeer-簡短範例--cs"></a>
### 簡短範例 · .cs

發行套件中的外部組件範例需要額外的相依性。

```csharp
using System.Net.PeerToPeer;

System.Console.WriteLine(typeof(PnrpPermission).Name);
```

<a name="entry-csharp-using-system-net-peertopeer-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Net.PeerToPeer;
using System;

var scope = PnrpScope.All;
Console.WriteLine(scope);
```

<a name="entry-csharp-using-system-net-peertopeer-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Net.PeerToPeer](https://learn.microsoft.com/dotnet/api/system.net.peertopeer?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-quic"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic)

<a name="entry-csharp-using-system-net-quic-using-systemnetquic"></a>
## `using System.Net.Quic;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-quic-用途"></a>
### 用途

表示 QUIC 連線與多工串流。

代表型別 `QuicConnection`.

<a name="entry-csharp-using-system-net-quic-何時使用"></a>
### 何時使用

選擇 QUIC 前先檢查 `QuicConnection.IsSupported`，若目前平台不支援，請提供其他傳輸方式。

<a name="entry-csharp-using-system-net-quic-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Net.Quic;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Net.Quic.dll`

<a name="entry-csharp-using-system-net-quic-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Net.Quic;

System.Console.WriteLine(typeof(QuicConnection).Name);
```

<a name="entry-csharp-using-system-net-quic-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Net.Quic;
using System;

Console.WriteLine(QuicConnection.IsSupported);
```

<a name="entry-csharp-using-system-net-quic-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Net.Quic](https://learn.microsoft.com/dotnet/api/system.net.quic?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-security"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security)

<a name="entry-csharp-using-system-net-security-using-systemnetsecurity"></a>
## `using System.Net.Security;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-security-用途"></a>
### 用途

設定 TLS 與受保護串流的驗證。

代表型別 `SslClientAuthenticationOptions`.

<a name="entry-csharp-using-system-net-security-何時使用"></a>
### 何時使用

應用程式透過 `SslStream` 直接管理用戶端 TLS 時，請在 `SslClientAuthenticationOptions.TargetHost` 設定預期的伺服器 DNS 名稱。

<a name="entry-csharp-using-system-net-security-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Net.Security;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Net.Primitives.dll`, `System.Net.Security.dll`
- 組件將型別轉送到另一個 DLL `System.Net.Primitives.dll`, `System.Net.Security.dll`

<a name="entry-csharp-using-system-net-security-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Net.Security;

System.Console.WriteLine(typeof(SslClientAuthenticationOptions).Name);
```

<a name="entry-csharp-using-system-net-security-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Net.Security;
using System;

var options = new SslClientAuthenticationOptions { TargetHost = "example.invalid" };
Console.WriteLine(options.TargetHost);
```

<a name="entry-csharp-using-system-net-security-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Net.Security](https://learn.microsoft.com/dotnet/api/system.net.security?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-serversentevents"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents)

<a name="entry-csharp-using-system-net-serversentevents-using-systemnetserversentevents"></a>
## `using System.Net.ServerSentEvents;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-serversentevents-用途"></a>
### 用途

剖析並格式化 Server-Sent Events 串流。

代表型別 `SseParser`.

<a name="entry-csharp-using-system-net-serversentevents-何時使用"></a>
### 何時使用

伺服器回傳持續開啟的 `text/event-stream` 時，可用 `SseParser` 逐一讀取完整事件。

<a name="entry-csharp-using-system-net-serversentevents-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Net.ServerSentEvents;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Net.ServerSentEvents.dll`

<a name="entry-csharp-using-system-net-serversentevents-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Net.ServerSentEvents;

System.Console.WriteLine(typeof(SseParser).Name);
```

<a name="entry-csharp-using-system-net-serversentevents-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Net.ServerSentEvents;
using System;

using var stream = new System.IO.MemoryStream("data: ready\n\n"u8.ToArray());
foreach (var item in SseParser.Create(stream).Enumerate())
    Console.WriteLine(item.Data);
```

<a name="entry-csharp-using-system-net-serversentevents-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Net.ServerSentEvents](https://learn.microsoft.com/dotnet/api/system.net.serversentevents?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-sockets"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets)

<a name="entry-csharp-using-system-net-sockets-using-systemnetsockets"></a>
## `using System.Net.Sockets;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-sockets-用途"></a>
### 用途

表示傳輸端點與低階通訊端用戶端或伺服器。

代表型別 `Socket`.

<a name="entry-csharp-using-system-net-sockets-何時使用"></a>
### 何時使用

實作需要明確控制位址家族、串流類型與 TCP 輸入輸出的通訊協定時，可使用 `Socket`。

<a name="entry-csharp-using-system-net-sockets-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Net.Sockets;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Net.Primitives.dll`, `System.Net.Sockets.dll`
- 組件將型別轉送到另一個 DLL `System.Net.Primitives.dll`, `System.Net.Sockets.dll`

<a name="entry-csharp-using-system-net-sockets-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Net.Sockets;

System.Console.WriteLine(typeof(Socket).Name);
```

<a name="entry-csharp-using-system-net-sockets-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Net.Sockets;
using System;

using var socket = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
Console.WriteLine(socket.SocketType);
```

<a name="entry-csharp-using-system-net-sockets-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Net.Sockets](https://learn.microsoft.com/dotnet/api/system.net.sockets?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-websockets"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets)

<a name="entry-csharp-using-system-net-websockets-using-systemnetwebsockets"></a>
## `using System.Net.WebSockets;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-websockets-用途"></a>
### 用途

定義 WebSocket 工作階段、訊框與關閉狀態。

代表型別 `ClientWebSocket`.

<a name="entry-csharp-using-system-net-websockets-何時使用"></a>
### 何時使用

在即時更新用戶端中，可讀取 `ClientWebSocket.State`，判斷該從雙向連線讀取資料還是關閉連線。

<a name="entry-csharp-using-system-net-websockets-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Net.WebSockets;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Net.HttpListener.dll`, `System.Net.WebSockets.Client.dll`, `System.Net.WebSockets.dll`
- 組件將型別轉送到另一個 DLL `System.Net.HttpListener.dll`, `System.Net.WebSockets.Client.dll`, `System.Net.WebSockets.dll`

<a name="entry-csharp-using-system-net-websockets-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Net.WebSockets;

System.Console.WriteLine(typeof(ClientWebSocket).Name);
```

<a name="entry-csharp-using-system-net-websockets-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Net.WebSockets;
using System;

using var socket = new ClientWebSocket();
Console.WriteLine(socket.State);
```

<a name="entry-csharp-using-system-net-websockets-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Net.WebSockets](https://learn.microsoft.com/dotnet/api/system.net.websockets?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net)

<a name="entry-csharp-using-system-net-using-systemnet"></a>
## `using System.Net;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-用途"></a>
### 用途

表示 IP 位址、端點、Cookie 與連線設定。

代表型別 `IPAddress`.

<a name="entry-csharp-using-system-net-何時使用"></a>
### 何時使用

設定僅接受本機連線的測試服務時，在 `IPEndPoint` 指定 `IPAddress.Loopback` 與連接埠。

<a name="entry-csharp-using-system-net-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Net;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Net.HttpListener.dll`, `System.Net.NameResolution.dll`, `System.Net.Primitives.dll`, `System.Net.Requests.dll`, `System.Net.WebClient.dll`, `System.Net.WebHeaderCollection.dll`, `System.Net.WebProxy.dll`, `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Net.HttpListener.dll`, `System.Net.NameResolution.dll`, `System.Net.Primitives.dll`, `System.Net.Requests.dll`, `System.Net.WebClient.dll`, `System.Net.WebHeaderCollection.dll`, `System.Net.WebProxy.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Net;

System.Console.WriteLine(typeof(IPAddress).Name);
```

<a name="entry-csharp-using-system-net-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Net;
using System;

var endpoint = new IPEndPoint(IPAddress.Loopback, 8080);
Console.WriteLine(endpoint.Port);
```

<a name="entry-csharp-using-system-net-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Net](https://learn.microsoft.com/dotnet/api/system.net?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-numerics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics)

<a name="entry-csharp-using-system-numerics-using-systemnumerics"></a>
## `using System.Numerics;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-numerics-用途"></a>
### 用途

提供任意大小的整數、複數及數值向量。

代表型別 `BigInteger`.

<a name="entry-csharp-using-system-numerics-何時使用"></a>
### 何時使用

可能超過 `long` 的計算可使用 `BigInteger`，轉回固定位元寬度整數前請檢查範圍。

<a name="entry-csharp-using-system-numerics-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Numerics;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`, `System.Runtime.Numerics.dll`
- 組件將型別轉送到另一個 DLL `System.Numerics.Vectors.dll`, `System.Private.CoreLib.dll`, `System.Runtime.Numerics.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-numerics-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Numerics;

System.Console.WriteLine(typeof(BigInteger).Name);
```

<a name="entry-csharp-using-system-numerics-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Numerics;
using System;

BigInteger total = BigInteger.Pow(2, 80);
Console.WriteLine(total > long.MaxValue);
```

<a name="entry-csharp-using-system-numerics-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Numerics](https://learn.microsoft.com/dotnet/api/system.numerics?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection-emit"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit)

<a name="entry-csharp-using-system-reflection-emit-using-systemreflectionemit"></a>
## `using System.Reflection.Emit;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-emit-用途"></a>
### 用途

在執行階段建立方法，並為產生的程式碼發出 IL。

代表型別 `DynamicMethod`.

<a name="entry-csharp-using-system-reflection-emit-何時使用"></a>
### 何時使用

執行階段支援動態程式碼時，可用 `DynamicMethod` 從 IL 產生供重複呼叫的小型委派。

<a name="entry-csharp-using-system-reflection-emit-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Reflection.Emit;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`, `System.Reflection.Emit.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`, `System.Reflection.Emit.ILGeneration.dll`, `System.Reflection.Emit.Lightweight.dll`, `System.Reflection.Emit.dll`, `System.Reflection.Primitives.dll`

<a name="entry-csharp-using-system-reflection-emit-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Reflection.Emit;

System.Console.WriteLine(typeof(DynamicMethod).Name);
```

<a name="entry-csharp-using-system-reflection-emit-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Reflection.Emit;
using System;

var method = new DynamicMethod("Constant", typeof(int), Type.EmptyTypes);
var il = method.GetILGenerator();
il.Emit(OpCodes.Ldc_I4, 42);
il.Emit(OpCodes.Ret);
Console.WriteLine(method.CreateDelegate<Func<int>>()());
```

<a name="entry-csharp-using-system-reflection-emit-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Reflection.Emit](https://learn.microsoft.com/dotnet/api/system.reflection.emit?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection-metadata-ecma335"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335)

<a name="entry-csharp-using-system-reflection-metadata-ecma335-using-systemreflectionmetadataecma335"></a>
## `using System.Reflection.Metadata.Ecma335;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-metadata-ecma335-用途"></a>
### 用途

建立或解碼 ECMA-335 中繼資料表格與權杖。

代表型別 `MetadataBuilder`.

<a name="entry-csharp-using-system-reflection-metadata-ecma335-何時使用"></a>
### 何時使用

若 .NET 中繼資料表格列需要字串堆積控制代碼，可使用 `MetadataBuilder.GetOrAddString`。

<a name="entry-csharp-using-system-reflection-metadata-ecma335-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Reflection.Metadata.Ecma335;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Reflection.Metadata.dll`

<a name="entry-csharp-using-system-reflection-metadata-ecma335-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Reflection.Metadata.Ecma335;

System.Console.WriteLine(typeof(MetadataBuilder).Name);
```

<a name="entry-csharp-using-system-reflection-metadata-ecma335-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Reflection.Metadata.Ecma335;
using System;

var tables = new MetadataBuilder();
var name = tables.GetOrAddString("Example");
Console.WriteLine(name.IsNil);
```

<a name="entry-csharp-using-system-reflection-metadata-ecma335-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Reflection.Metadata.Ecma335](https://learn.microsoft.com/dotnet/api/system.reflection.metadata.ecma335?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection-metadata"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata)

<a name="entry-csharp-using-system-reflection-metadata-using-systemreflectionmetadata"></a>
## `using System.Reflection.Metadata;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-metadata-用途"></a>
### 用途

不執行目標組件即可讀取或建立受控中繼資料。

代表型別 `BlobBuilder`.

<a name="entry-csharp-using-system-reflection-metadata-何時使用"></a>
### 何時使用

組件工具若要建立中繼資料 Blob 的確切位元組序列，可使用 `BlobBuilder`。

<a name="entry-csharp-using-system-reflection-metadata-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Reflection.Metadata;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`, `System.Reflection.Metadata.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-reflection-metadata-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Reflection.Metadata;

System.Console.WriteLine(typeof(BlobBuilder).Name);
```

<a name="entry-csharp-using-system-reflection-metadata-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Reflection.Metadata;
using System;

var blob = new BlobBuilder();
blob.WriteByte(42);
Console.WriteLine(blob.Count);
```

<a name="entry-csharp-using-system-reflection-metadata-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Reflection.Metadata](https://learn.microsoft.com/dotnet/api/system.reflection.metadata?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection-portableexecutable"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable)

<a name="entry-csharp-using-system-reflection-portableexecutable-using-systemreflectionportableexecutable"></a>
## `using System.Reflection.PortableExecutable;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-portableexecutable-用途"></a>
### 用途

檢查可執行檔和 DLL 的 PE 與 CLR 標頭。

代表型別 `PEReader`.

<a name="entry-csharp-using-system-reflection-portableexecutable-何時使用"></a>
### 何時使用

檢查磁碟上 DLL 的中繼資料表格前，可先用 `PEReader.HasMetadata` 確認是否含有 .NET 中繼資料。

<a name="entry-csharp-using-system-reflection-portableexecutable-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Reflection.PortableExecutable;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Reflection.Metadata.dll`

<a name="entry-csharp-using-system-reflection-portableexecutable-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Reflection.PortableExecutable;

System.Console.WriteLine(typeof(PEReader).Name);
```

<a name="entry-csharp-using-system-reflection-portableexecutable-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Reflection.PortableExecutable;
using System;

using var file = System.IO.File.OpenRead(typeof(object).Assembly.Location);
using var pe = new PEReader(file);
Console.WriteLine(pe.HasMetadata);
```

<a name="entry-csharp-using-system-reflection-portableexecutable-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Reflection.PortableExecutable](https://learn.microsoft.com/dotnet/api/system.reflection.portableexecutable?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection)

<a name="entry-csharp-using-system-reflection-using-systemreflection"></a>
## `using System.Reflection;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-用途"></a>
### 用途

檢查 CLR 型別、屬性、建構函式與成員。

代表型別 `BindingFlags`.

<a name="entry-csharp-using-system-reflection-何時使用"></a>
### 何時使用

診斷時可明確指定 `BindingFlags`，以 `GetProperty` 尋找執行階段型別的屬性，並處理找不到的情況。

<a name="entry-csharp-using-system-reflection-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Reflection;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Reflection.DispatchProxy.dll`, `System.Reflection.Metadata.dll`, `System.Reflection.TypeExtensions.dll`
- 組件將型別轉送到另一個 DLL `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Reflection.DispatchProxy.dll`, `System.Reflection.TypeExtensions.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-reflection-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Reflection;

System.Console.WriteLine(typeof(BindingFlags).Name);
```

<a name="entry-csharp-using-system-reflection-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Reflection;
using System;

var property = typeof(string).GetProperty("Length", BindingFlags.Instance | BindingFlags.Public);
Console.WriteLine(property?.PropertyType.Name);
```

<a name="entry-csharp-using-system-reflection-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Reflection](https://learn.microsoft.com/dotnet/api/system.reflection?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-resources"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources)

<a name="entry-csharp-using-system-resources-using-systemresources"></a>
## `using System.Resources;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-resources-用途"></a>
### 用途

讀取、寫入與選取已當地語系化的編譯資源。

代表型別 `ResourceWriter`.

<a name="entry-csharp-using-system-resources-何時使用"></a>
### 何時使用

若要將介面文字等索引鍵值對轉成二進位 `.resources` 資料，可使用 `ResourceWriter`。

<a name="entry-csharp-using-system-resources-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Resources;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`, `System.Resources.Writer.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`, `System.Resources.Writer.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-resources-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Resources;

System.Console.WriteLine(typeof(ResourceWriter).Name);
```

<a name="entry-csharp-using-system-resources-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Resources;
using System;

using var data = new System.IO.MemoryStream();
using var writer = new ResourceWriter(data);
writer.AddResource("Message", "Ready");
writer.Generate();
Console.WriteLine(data.Length > 0);
```

<a name="entry-csharp-using-system-resources-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Resources](https://learn.microsoft.com/dotnet/api/system.resources?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-compilerservices"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices)

<a name="entry-csharp-using-system-runtime-compilerservices-using-systemruntimecompilerservices"></a>
## `using System.Runtime.CompilerServices;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-compilerservices-用途"></a>
### 用途

提供編譯器與執行階段使用的屬性和輔助功能。

代表型別 `CallerMemberNameAttribute`.

<a name="entry-csharp-using-system-runtime-compilerservices-何時使用"></a>
### 何時使用

若要讓記錄輔助函式自動取得呼叫端成員名稱，請在選擇性參數上加上 `[CallerMemberName]`。

<a name="entry-csharp-using-system-runtime-compilerservices-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.CompilerServices;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Linq.Expressions.dll`, `System.Private.CoreLib.dll`, `System.Runtime.CompilerServices.VisualC.dll`, `System.Runtime.InteropServices.dll`
- 組件將型別轉送到另一個 DLL `System.Diagnostics.Contracts.dll`, `System.Linq.Expressions.dll`, `System.Private.CoreLib.dll`, `System.Runtime.CompilerServices.VisualC.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-compilerservices-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Runtime.CompilerServices;

System.Console.WriteLine(typeof(CallerMemberNameAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-compilerservices-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.CompilerServices;
using System;

void ShowCaller([CallerMemberName] string caller = "") => Console.WriteLine(caller);
void Update() => ShowCaller();
Update();
```

<a name="entry-csharp-using-system-runtime-compilerservices-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Runtime.CompilerServices](https://learn.microsoft.com/dotnet/api/system.runtime.compilerservices?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-constrainedexecution"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution)

<a name="entry-csharp-using-system-runtime-constrainedexecution-using-systemruntimeconstrainedexecution"></a>
## `using System.Runtime.ConstrainedExecution;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-constrainedexecution-用途"></a>
### 用途

包含舊版可靠性合約與受條件約束執行的標記。

代表型別 `Cer`.

<a name="entry-csharp-using-system-runtime-constrainedexecution-何時使用"></a>
### 何時使用

移植 .NET Framework 程式碼時，可檢視 `Cer` 與舊版可靠性註記，確認目標執行階段提供的保證。

<a name="entry-csharp-using-system-runtime-constrainedexecution-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.ConstrainedExecution;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-constrainedexecution-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Runtime.ConstrainedExecution;

System.Console.WriteLine(typeof(Cer).Name);
```

<a name="entry-csharp-using-system-runtime-constrainedexecution-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.ConstrainedExecution;
using System;

Console.WriteLine(Cer.Success);
```

<a name="entry-csharp-using-system-runtime-constrainedexecution-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Runtime.ConstrainedExecution](https://learn.microsoft.com/dotnet/api/system.runtime.constrainedexecution?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-exceptionservices"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices)

<a name="entry-csharp-using-system-runtime-exceptionservices-using-systemruntimeexceptionservices"></a>
## `using System.Runtime.ExceptionServices;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-exceptionservices-用途"></a>
### 用途

傳遞例外狀況資訊，同時保留其傳播詳細資料。

代表型別 `ExceptionDispatchInfo`.

<a name="entry-csharp-using-system-runtime-exceptionservices-何時使用"></a>
### 何時使用

若要保留原始堆疊資訊並於稍後重新擲回例外狀況，可使用 `ExceptionDispatchInfo.Capture`。

<a name="entry-csharp-using-system-runtime-exceptionservices-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.ExceptionServices;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-exceptionservices-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Runtime.ExceptionServices;

System.Console.WriteLine(typeof(ExceptionDispatchInfo).Name);
```

<a name="entry-csharp-using-system-runtime-exceptionservices-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.ExceptionServices;
using System;

try { throw new InvalidOperationException("example"); }
catch (Exception error)
{
    var captured = ExceptionDispatchInfo.Capture(error);
    Console.WriteLine(captured.SourceException.Message);
}
```

<a name="entry-csharp-using-system-runtime-exceptionservices-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Runtime.ExceptionServices](https://learn.microsoft.com/dotnet/api/system.runtime.exceptionservices?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-comtypes"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes)

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-using-systemruntimeinteropservicescomtypes"></a>
## `using System.Runtime.InteropServices.ComTypes;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-用途"></a>
### 用途

表示 Windows 互通作業所需的 COM 介面與配置。

代表型別 `STATSTG`.

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-何時使用"></a>
### 何時使用

Windows COM 元件透過 `IStream.Stat` 傳回串流大小時，可讀取 `STATSTG.cbSize`。

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.InteropServices.ComTypes;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Runtime.InteropServices.ComTypes;

System.Console.WriteLine(typeof(STATSTG).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.InteropServices.ComTypes;
using System;

var storage = new STATSTG { cbSize = 128 };
Console.WriteLine(storage.cbSize);
```

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Runtime.InteropServices.ComTypes](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.comtypes?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-java"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java)

<a name="entry-csharp-using-system-runtime-interopservices-java-using-systemruntimeinteropservicesjava"></a>
## `using System.Runtime.InteropServices.Java;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-java-用途"></a>
### 用途

提供跨越 Java 執行階段邊界的 CLR 基礎設施。

代表型別 `JavaMarshal`.

<a name="entry-csharp-using-system-runtime-interopservices-java-何時使用"></a>
### 何時使用

執行階段有提供橋接，且配接器需要在 .NET 與 Java 之間傳遞值時，可查閱 `JavaMarshal`。

<a name="entry-csharp-using-system-runtime-interopservices-java-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.InteropServices.Java;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-interopservices-java-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Runtime.InteropServices.Java;

System.Console.WriteLine(typeof(JavaMarshal).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-java-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.InteropServices.Java;
using System;

Console.WriteLine(typeof(JavaMarshal).Assembly.GetName().Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-java-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Runtime.InteropServices.Java](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.java?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-javascript"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript)

<a name="entry-csharp-using-system-runtime-interopservices-javascript-using-systemruntimeinteropservicesjavascript"></a>
## `using System.Runtime.InteropServices.JavaScript;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-javascript-用途"></a>
### 用途

在受支援的瀏覽器或 WebAssembly 執行階段連接 .NET 與 JavaScript。

代表型別 `JSImportAttribute`.

<a name="entry-csharp-using-system-runtime-interopservices-javascript-何時使用"></a>
### 何時使用

瀏覽器中的 .NET 應用程式要呼叫匯入的 JavaScript 模組函式時，可在對應的部分宣告加上 `JSImport`。

<a name="entry-csharp-using-system-runtime-interopservices-javascript-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.InteropServices.JavaScript;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Runtime.InteropServices.JavaScript.dll`

<a name="entry-csharp-using-system-runtime-interopservices-javascript-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Runtime.InteropServices.JavaScript;

System.Console.WriteLine(typeof(JSImportAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-javascript-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.InteropServices.JavaScript;
using System;

Console.WriteLine(typeof(JSImportAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-javascript-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Runtime.InteropServices.JavaScript](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.javascript?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-marshalling"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling)

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-using-systemruntimeinteropservicesmarshalling"></a>
## `using System.Runtime.InteropServices.Marshalling;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-用途"></a>
### 用途

設定產生的互通程式碼如何在受控與原生端之間轉換資料。

代表型別 `MarshalUsingAttribute`.

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-何時使用"></a>
### 何時使用

原生呼叫參數需要明確轉換，例如將 .NET 字串轉成 UTF-8 時，可使用 `MarshalUsingAttribute`。

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.InteropServices.Marshalling;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Runtime.InteropServices.Marshalling;

System.Console.WriteLine(typeof(MarshalUsingAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.InteropServices.Marshalling;
using System;

var rule = new MarshalUsingAttribute(typeof(Utf8StringMarshaller));
Console.WriteLine(rule.NativeType?.Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Runtime.InteropServices.Marshalling](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.marshalling?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-objectivec"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec)

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-using-systemruntimeinteropservicesobjectivec"></a>
## `using System.Runtime.InteropServices.ObjectiveC;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-用途"></a>
### 用途

包含 Apple 平台上具追蹤功能的 Objective-C 互通型別。

代表型別 `ObjectiveCTrackedTypeAttribute`.

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-何時使用"></a>
### 何時使用

檢視 Apple 專用 Objective-C 互通執行階段所追蹤的型別時，可查閱 `ObjectiveCTrackedTypeAttribute`。

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.InteropServices.ObjectiveC;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Runtime.InteropServices.ObjectiveC;

System.Console.WriteLine(typeof(ObjectiveCTrackedTypeAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.InteropServices.ObjectiveC;
using System;

Console.WriteLine(typeof(ObjectiveCTrackedTypeAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Runtime.InteropServices.ObjectiveC](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.objectivec?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-swift"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift)

<a name="entry-csharp-using-system-runtime-interopservices-swift-using-systemruntimeinteropservicesswift"></a>
## `using System.Runtime.InteropServices.Swift;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-swift-用途"></a>
### 用途

表示依 Swift 呼叫慣例傳遞的值。

代表型別 `SwiftError`.

<a name="entry-csharp-using-system-runtime-interopservices-swift-何時使用"></a>
### 何時使用

若 Swift ABI 邊界的原生宣告需要表示 Swift 專用錯誤參數，可使用 `SwiftError`。

<a name="entry-csharp-using-system-runtime-interopservices-swift-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.InteropServices.Swift;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-interopservices-swift-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Runtime.InteropServices.Swift;

System.Console.WriteLine(typeof(SwiftError).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-swift-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.InteropServices.Swift;
using System;

Console.WriteLine(typeof(SwiftError).IsValueType);
```

<a name="entry-csharp-using-system-runtime-interopservices-swift-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Runtime.InteropServices.Swift](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.swift?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices)

<a name="entry-csharp-using-system-runtime-interopservices-using-systemruntimeinteropservices"></a>
## `using System.Runtime.InteropServices;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-用途"></a>
### 用途

提供平台詳細資料，並描述受控和原生程式碼的互通方式。

代表型別 `RuntimeInformation`.

<a name="entry-csharp-using-system-runtime-interopservices-何時使用"></a>
### 何時使用

可使用 `RuntimeInformation.ProcessArchitecture` 選取符合目前處理程序架構的原生程式庫組建。

<a name="entry-csharp-using-system-runtime-interopservices-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.InteropServices;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Collections.Immutable.dll`, `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Text.Json.dll`
- 組件將型別轉送到另一個 DLL `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-interopservices-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Runtime.InteropServices;

System.Console.WriteLine(typeof(RuntimeInformation).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.InteropServices;
using System;

Console.WriteLine(RuntimeInformation.ProcessArchitecture);
```

<a name="entry-csharp-using-system-runtime-interopservices-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Runtime.InteropServices](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-intrinsics-arm"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm)

<a name="entry-csharp-using-system-runtime-intrinsics-arm-using-systemruntimeintrinsicsarm"></a>
## `using System.Runtime.Intrinsics.Arm;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-intrinsics-arm-用途"></a>
### 用途

提供 ARM 專用的向量與處理器指令。

代表型別 `AdvSimd`.

<a name="entry-csharp-using-system-runtime-intrinsics-arm-何時使用"></a>
### 何時使用

採用 ARM Advanced SIMD 路徑前請檢查 `AdvSimd.IsSupported`，並保留可在其他硬體執行的路徑。

<a name="entry-csharp-using-system-runtime-intrinsics-arm-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.Intrinsics.Arm;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-intrinsics-arm-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Runtime.Intrinsics.Arm;

System.Console.WriteLine(typeof(AdvSimd).Name);
```

<a name="entry-csharp-using-system-runtime-intrinsics-arm-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.Intrinsics.Arm;
using System;

Console.WriteLine(AdvSimd.IsSupported);
```

<a name="entry-csharp-using-system-runtime-intrinsics-arm-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Runtime.Intrinsics.Arm](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.arm?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-intrinsics-wasm"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm)

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-using-systemruntimeintrinsicswasm"></a>
## `using System.Runtime.Intrinsics.Wasm;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-用途"></a>
### 用途

提供 WebAssembly 目標的封裝 SIMD 指令。

代表型別 `PackedSimd`.

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-何時使用"></a>
### 何時使用

在 WebAssembly 組建採用封裝向量前，請先檢查 `PackedSimd.IsSupported`。

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.Intrinsics.Wasm;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Runtime.Intrinsics.Wasm;

System.Console.WriteLine(typeof(PackedSimd).Name);
```

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.Intrinsics.Wasm;
using System;

Console.WriteLine(PackedSimd.IsSupported);
```

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Runtime.Intrinsics.Wasm](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.wasm?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-intrinsics-x86"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86)

<a name="entry-csharp-using-system-runtime-intrinsics-x86-using-systemruntimeintrinsicsx86"></a>
## `using System.Runtime.Intrinsics.X86;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-intrinsics-x86-用途"></a>
### 用途

提供 x86 與 x64 的向量和處理器指令。

代表型別 `Avx2`.

<a name="entry-csharp-using-system-runtime-intrinsics-x86-何時使用"></a>
### 何時使用

可用 `Avx2.IsSupported` 選取經量測的 AVX2 資料處理迴圈，並保留可攜版本。

<a name="entry-csharp-using-system-runtime-intrinsics-x86-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.Intrinsics.X86;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-intrinsics-x86-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Runtime.Intrinsics.X86;

System.Console.WriteLine(typeof(Avx2).Name);
```

<a name="entry-csharp-using-system-runtime-intrinsics-x86-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.Intrinsics.X86;
using System;

Console.WriteLine(Avx2.IsSupported);
```

<a name="entry-csharp-using-system-runtime-intrinsics-x86-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Runtime.Intrinsics.X86](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.x86?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-intrinsics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics)

<a name="entry-csharp-using-system-runtime-intrinsics-using-systemruntimeintrinsics"></a>
## `using System.Runtime.Intrinsics;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-intrinsics-用途"></a>
### 用途

建立用於資料平行運算的固定寬度向量值。

代表型別 `Vector128`.

<a name="entry-csharp-using-system-runtime-intrinsics-何時使用"></a>
### 何時使用

若量測顯示高頻迴圈適合同時處理多個相同寬度的元素，可使用 `Vector128`。

<a name="entry-csharp-using-system-runtime-intrinsics-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.Intrinsics;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-intrinsics-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Runtime.Intrinsics;

System.Console.WriteLine(typeof(Vector128).Name);
```

<a name="entry-csharp-using-system-runtime-intrinsics-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.Intrinsics;
using System;

var vector = Vector128.Create(4);
Console.WriteLine(vector.GetElement(0));
```

<a name="entry-csharp-using-system-runtime-intrinsics-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Runtime.Intrinsics](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-loader"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader)

<a name="entry-csharp-using-system-runtime-loader-using-systemruntimeloader"></a>
## `using System.Runtime.Loader;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-loader-用途"></a>
### 用途

區隔組件載入內容與其解析規則。

代表型別 `AssemblyLoadContext`.

<a name="entry-csharp-using-system-runtime-loader-何時使用"></a>
### 何時使用

外掛應用程式要診斷特定組件由哪個內容載入時，可使用 `AssemblyLoadContext.GetLoadContext`。

<a name="entry-csharp-using-system-runtime-loader-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.Loader;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-loader-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Runtime.Loader;

System.Console.WriteLine(typeof(AssemblyLoadContext).Name);
```

<a name="entry-csharp-using-system-runtime-loader-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.Loader;
using System;

var current = AssemblyLoadContext.GetLoadContext(typeof(object).Assembly);
Console.WriteLine(current?.Name);
```

<a name="entry-csharp-using-system-runtime-loader-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Runtime.Loader](https://learn.microsoft.com/dotnet/api/system.runtime.loader?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-remoting"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting)

<a name="entry-csharp-using-system-runtime-remoting-using-systemruntimeremoting"></a>
## `using System.Runtime.Remoting;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-remoting-用途"></a>
### 用途

包含 ObjectHandle 等舊版相容性型別。

代表型別 `ObjectHandle`.

<a name="entry-csharp-using-system-runtime-remoting-何時使用"></a>
### 何時使用

舊版啟用介面仍傳回包裝值時，可在相容性程式碼使用 `ObjectHandle.Unwrap` 取出原值。

<a name="entry-csharp-using-system-runtime-remoting-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.Remoting;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-remoting-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Runtime.Remoting;

System.Console.WriteLine(typeof(ObjectHandle).Name);
```

<a name="entry-csharp-using-system-runtime-remoting-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.Remoting;
using System;

var handle = new ObjectHandle("hello");
Console.WriteLine(handle.Unwrap());
```

<a name="entry-csharp-using-system-runtime-remoting-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Runtime.Remoting](https://learn.microsoft.com/dotnet/api/system.runtime.remoting?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization-datacontracts"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts)

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-using-systemruntimeserializationdatacontracts"></a>
## `using System.Runtime.Serialization.DataContracts;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-用途"></a>
### 用途

包含資料合約中繼資料的基礎設施。

代表型別 `DataContract`.

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-何時使用"></a>
### 何時使用

診斷序列化程式實作，或組件與合約表示的相容性時，可檢查 `DataContract` 型別。

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.Serialization.DataContracts;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.DataContractSerialization.dll`
- 組件將型別轉送到另一個 DLL `System.Private.DataContractSerialization.dll`

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Runtime.Serialization.DataContracts;

System.Console.WriteLine(typeof(DataContract).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.Serialization.DataContracts;
using System;

Console.WriteLine(typeof(DataContract).FullName);
```

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Runtime.Serialization.DataContracts](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.datacontracts?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization-formatters-binary"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary)

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-using-systemruntimeserializationformattersbinary"></a>
## `using System.Runtime.Serialization.Formatters.Binary;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-用途"></a>
### 用途

指出供移轉作業辨識的已淘汰 BinaryFormatter API。

代表型別 `BinaryFormatter`.

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-何時使用"></a>
### 何時使用

移轉舊格式時，可先找出 `BinaryFormatter` 參照，再規劃改用具有明確結構描述的受支援格式。

在 .NET 10 上，BinaryFormatter 內建的序列化方法會擲出 PlatformNotSupportedException。

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.Serialization.Formatters.Binary;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Runtime.Serialization.Formatters.dll`
- 組件將型別轉送到另一個 DLL `System.Runtime.Serialization.Formatters.dll`

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Runtime.Serialization.Formatters.Binary;

#pragma warning disable SYSLIB0011
System.Console.WriteLine(typeof(BinaryFormatter).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.Serialization.Formatters.Binary;
using System;

#pragma warning disable SYSLIB0011
Console.WriteLine(typeof(BinaryFormatter).Name);
#pragma warning restore SYSLIB0011
```

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-相關主題"></a>
### 相關主題

- [Microsoft Learn · BinaryFormatter](https://learn.microsoft.com/dotnet/standard/serialization/binaryformatter-migration-guide)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization-formatters"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters)

<a name="entry-csharp-using-system-runtime-serialization-formatters-using-systemruntimeserializationformatters"></a>
## `using System.Runtime.Serialization.Formatters;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-formatters-用途"></a>
### 用途

包含舊版格式器 API 的相容性列舉。

代表型別 `TypeFilterLevel`.

<a name="entry-csharp-using-system-runtime-serialization-formatters-何時使用"></a>
### 何時使用

移轉舊資料時，可將 `TypeFilterLevel` 視為舊版格式器設定。

<a name="entry-csharp-using-system-runtime-serialization-formatters-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.Serialization.Formatters;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Runtime.Serialization.Formatters.dll`
- 組件將型別轉送到另一個 DLL `System.Runtime.Serialization.Formatters.dll`

<a name="entry-csharp-using-system-runtime-serialization-formatters-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Runtime.Serialization.Formatters;

System.Console.WriteLine(typeof(TypeFilterLevel).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-formatters-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.Serialization.Formatters;
using System;

Console.WriteLine(typeof(TypeFilterLevel).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-formatters-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Runtime.Serialization.Formatters](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.formatters?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization-json"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json)

<a name="entry-csharp-using-system-runtime-serialization-json-using-systemruntimeserializationjson"></a>
## `using System.Runtime.Serialization.Json;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-json-用途"></a>
### 用途

為以資料合約為基礎的程式碼讀寫 JSON。

代表型別 `DataContractJsonSerializer`.

<a name="entry-csharp-using-system-runtime-serialization-json-何時使用"></a>
### 何時使用

既有用戶端已依賴此 JSON 資料合約表示時，可使用 `DataContractJsonSerializer` 維持互通。

<a name="entry-csharp-using-system-runtime-serialization-json-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.Serialization.Json;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.DataContractSerialization.dll`
- 組件將型別轉送到另一個 DLL `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Json.dll`

<a name="entry-csharp-using-system-runtime-serialization-json-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Runtime.Serialization.Json;

System.Console.WriteLine(typeof(DataContractJsonSerializer).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-json-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.Serialization.Json;
using System;

using var data = new System.IO.MemoryStream();
var serializer = new DataContractJsonSerializer(typeof(int));
serializer.WriteObject(data, 42);
Console.WriteLine(System.Text.Encoding.UTF8.GetString(data.ToArray()));
```

<a name="entry-csharp-using-system-runtime-serialization-json-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Runtime.Serialization.Json](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.json?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization)

<a name="entry-csharp-using-system-runtime-serialization-using-systemruntimeserialization"></a>
## `using System.Runtime.Serialization;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-用途"></a>
### 用途

依明確的資料合約序列化物件，並支援自訂解析程式。

代表型別 `DataContractSerializer`.

<a name="entry-csharp-using-system-runtime-serialization-何時使用"></a>
### 何時使用

兩個元件已共用 XML 資料合約，且需要雙向傳遞具型別的值時，可使用 `DataContractSerializer`。

<a name="entry-csharp-using-system-runtime-serialization-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.Serialization;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`, `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Formatters.dll`, `System.Runtime.Serialization.Primitives.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`, `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Formatters.dll`, `System.Runtime.Serialization.Json.dll`, `System.Runtime.Serialization.Primitives.dll`, `System.Runtime.Serialization.Schema.dll`, `System.Runtime.Serialization.Xml.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-serialization-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Runtime.Serialization;

System.Console.WriteLine(typeof(DataContractSerializer).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-實用範例--cs"></a>
### 實用範例 · .cs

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

<a name="entry-csharp-using-system-runtime-serialization-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Runtime.Serialization](https://learn.microsoft.com/dotnet/api/system.runtime.serialization?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-versioning"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning)

<a name="entry-csharp-using-system-runtime-versioning-using-systemruntimeversioning"></a>
## `using System.Runtime.Versioning;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-versioning-用途"></a>
### 用途

標記目標架構、平台與相容性需求。

代表型別 `TargetFrameworkAttribute`.

<a name="entry-csharp-using-system-runtime-versioning-何時使用"></a>
### 何時使用

可使用 `FrameworkName` 讀取組件中繼資料所記錄的目標架構系列與版本。

<a name="entry-csharp-using-system-runtime-versioning-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.Versioning;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-versioning-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Runtime.Versioning;

System.Console.WriteLine(typeof(TargetFrameworkAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-versioning-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.Versioning;
using System;

var framework = new FrameworkName(".NETCoreApp,Version=v10.0");
Console.WriteLine(framework.Version.Major);
```

<a name="entry-csharp-using-system-runtime-versioning-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Runtime.Versioning](https://learn.microsoft.com/dotnet/api/system.runtime.versioning?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime)

<a name="entry-csharp-using-system-runtime-using-systemruntime"></a>
## `using System.Runtime;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-用途"></a>
### 用途

提供 CLR 執行階段特性與記憶體回收設定。

代表型別 `GCSettings`.

<a name="entry-csharp-using-system-runtime-何時使用"></a>
### 何時使用

效能報告需要記錄處理程序的實際 GC 模式時，可讀取 `GCSettings.IsServerGC`。

<a name="entry-csharp-using-system-runtime-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Runtime;

System.Console.WriteLine(typeof(GCSettings).Name);
```

<a name="entry-csharp-using-system-runtime-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime;
using System;

Console.WriteLine(GCSettings.IsServerGC);
```

<a name="entry-csharp-using-system-runtime-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Runtime](https://learn.microsoft.com/dotnet/api/system.runtime?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-accesscontrol"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol)

<a name="entry-csharp-using-system-security-accesscontrol-using-systemsecurityaccesscontrol"></a>
## `using System.Security.AccessControl;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-accesscontrol-用途"></a>
### 用途

表示 Windows 存取控制清單、規則與存取權限。

代表型別 `AccessControlType`.

<a name="entry-csharp-using-system-security-accesscontrol-何時使用"></a>
### 何時使用

Windows 存取規則要允許或拒絕特定帳戶時，可選用 `AccessControlType`。

<a name="entry-csharp-using-system-security-accesscontrol-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Security.AccessControl;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `Microsoft.Win32.Registry.dll`, `System.IO.FileSystem.AccessControl.dll`, `System.Security.AccessControl.dll`, `System.Threading.AccessControl.dll`
- 組件將型別轉送到另一個 DLL `Microsoft.Win32.Registry.dll`, `System.IO.FileSystem.AccessControl.dll`, `System.Security.AccessControl.dll`, `System.Threading.AccessControl.dll`

<a name="entry-csharp-using-system-security-accesscontrol-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Security.AccessControl;

System.Console.WriteLine(typeof(AccessControlType).Name);
```

<a name="entry-csharp-using-system-security-accesscontrol-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Security.AccessControl;
using System;

var access = AccessControlType.Allow;
Console.WriteLine(access);
```

<a name="entry-csharp-using-system-security-accesscontrol-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Security.AccessControl](https://learn.microsoft.com/dotnet/api/system.security.accesscontrol?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-authentication-extendedprotection"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection)

<a name="entry-csharp-using-system-security-authentication-extendedprotection-using-systemsecurityauthenticationextendedprotection"></a>
## `using System.Security.Authentication.ExtendedProtection;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-authentication-extendedprotection-用途"></a>
### 用途

描述通道繫結與延伸驗證原則。

代表型別 `ExtendedProtectionPolicy`.

<a name="entry-csharp-using-system-security-authentication-extendedprotection-何時使用"></a>
### 何時使用

檢查 Windows 整合式驗證是否需要通道繫結時，可查閱 `ExtendedProtectionPolicy`。

<a name="entry-csharp-using-system-security-authentication-extendedprotection-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Security.Authentication.ExtendedProtection;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.ComponentModel.TypeConverter.dll`, `System.Net.Primitives.dll`, `System.Net.Security.dll`
- 組件將型別轉送到另一個 DLL `System.ComponentModel.TypeConverter.dll`, `System.Net.Primitives.dll`, `System.Net.Security.dll`

<a name="entry-csharp-using-system-security-authentication-extendedprotection-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Security.Authentication.ExtendedProtection;

System.Console.WriteLine(typeof(ExtendedProtectionPolicy).Name);
```

<a name="entry-csharp-using-system-security-authentication-extendedprotection-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Security.Authentication.ExtendedProtection;
using System;

var policy = new ExtendedProtectionPolicy(PolicyEnforcement.Never);
Console.WriteLine(policy.PolicyEnforcement);
```

<a name="entry-csharp-using-system-security-authentication-extendedprotection-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Security.Authentication.ExtendedProtection](https://learn.microsoft.com/dotnet/api/system.security.authentication.extendedprotection?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-authentication"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication)

<a name="entry-csharp-using-system-security-authentication-using-systemsecurityauthentication"></a>
## `using System.Security.Authentication;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-authentication-用途"></a>
### 用途

定義驗證錯誤與通訊協定識別碼。

代表型別 `SslProtocols`.

<a name="entry-csharp-using-system-security-authentication-何時使用"></a>
### 何時使用

若要由平台依原則協商 TLS 版本，可使用 `SslProtocols.None`。

<a name="entry-csharp-using-system-security-authentication-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Security.Authentication;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Net.Primitives.dll`, `System.Net.Security.dll`
- 組件將型別轉送到另一個 DLL `System.Net.Primitives.dll`, `System.Net.Security.dll`

<a name="entry-csharp-using-system-security-authentication-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Security.Authentication;

System.Console.WriteLine(typeof(SslProtocols).Name);
```

<a name="entry-csharp-using-system-security-authentication-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Security.Authentication;
using System;

var protocols = SslProtocols.None;
Console.WriteLine(protocols);
```

<a name="entry-csharp-using-system-security-authentication-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Security.Authentication](https://learn.microsoft.com/dotnet/api/system.security.authentication?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-claims"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims)

<a name="entry-csharp-using-system-security-claims-using-systemsecurityclaims"></a>
## `using System.Security.Claims;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-claims-用途"></a>
### 用途

表示授權判斷所需的宣告、身分識別及安全性主體。

代表型別 `Claim`.

<a name="entry-csharp-using-system-security-claims-何時使用"></a>
### 何時使用

驗證成功後，可使用 `Claim` 和 `ClaimsIdentity` 攜帶已驗證的姓名或其他使用者屬性。

<a name="entry-csharp-using-system-security-claims-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Security.Claims;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Security.Claims.dll`
- 組件將型別轉送到另一個 DLL `System.Security.Claims.dll`

<a name="entry-csharp-using-system-security-claims-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Security.Claims;

System.Console.WriteLine(typeof(Claim).Name);
```

<a name="entry-csharp-using-system-security-claims-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Security.Claims;
using System;

var identity = new ClaimsIdentity(new[] { new Claim(ClaimTypes.Name, "Example") }, "Demo");
Console.WriteLine(identity.Name);
```

<a name="entry-csharp-using-system-security-claims-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Security.Claims](https://learn.microsoft.com/dotnet/api/system.security.claims?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-cryptography-pkcs"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs)

<a name="entry-csharp-using-system-security-cryptography-pkcs-using-systemsecuritycryptographypkcs"></a>
## `using System.Security.Cryptography.Pkcs;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-cryptography-pkcs-用途"></a>
### 用途

表示已簽署或以數位信封封裝的 CMS/PKCS #7 訊息。

代表型別 `SignedCms`.

<a name="entry-csharp-using-system-security-cryptography-pkcs-何時使用"></a>
### 何時使用

驗證收到的 CMS 或 PKCS#7 容器內容簽章時，可使用 `SignedCms`。

<a name="entry-csharp-using-system-security-cryptography-pkcs-引擎中的可用性"></a>
### 引擎中的可用性

- 需要額外的組件參考 `using System.Security.Cryptography.Pkcs;`
- 組件 `System.Security.Cryptography.Pkcs.dll`
- 組件將型別轉送到另一個 DLL `System.Security.Cryptography.Pkcs.dll`

<a name="entry-csharp-using-system-security-cryptography-pkcs-簡短範例--cs"></a>
### 簡短範例 · .cs

發行套件中的外部組件範例需要額外的相依性。

```csharp
using System.Security.Cryptography.Pkcs;

System.Console.WriteLine(typeof(SignedCms).Name);
```

<a name="entry-csharp-using-system-security-cryptography-pkcs-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Security.Cryptography.Pkcs;
using System;

var cms = new SignedCms(new ContentInfo("sample"u8.ToArray()));
Console.WriteLine(cms.ContentInfo.Content.Length);
```

<a name="entry-csharp-using-system-security-cryptography-pkcs-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Security.Cryptography.Pkcs](https://learn.microsoft.com/dotnet/api/system.security.cryptography.pkcs?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-cryptography-x509certificates"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates)

<a name="entry-csharp-using-system-security-cryptography-x509certificates-using-systemsecuritycryptographyx509certificates"></a>
## `using System.Security.Cryptography.X509Certificates;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-cryptography-x509certificates-用途"></a>
### 用途

讀取與管理 X.509 憑證、憑證要求及憑證鏈。

代表型別 `X509Certificate2`.

<a name="entry-csharp-using-system-security-cryptography-x509certificates-何時使用"></a>
### 何時使用

驗證憑證之前，可用 `X500DistinguishedName` 表示或檢查 X.509 主體名稱。

<a name="entry-csharp-using-system-security-cryptography-x509certificates-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Security.Cryptography.X509Certificates;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Security.Cryptography.dll`
- 組件將型別轉送到另一個 DLL `System.Security.Cryptography.dll`, `System.Windows.Extensions.dll`

<a name="entry-csharp-using-system-security-cryptography-x509certificates-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Security.Cryptography.X509Certificates;

System.Console.WriteLine(typeof(X509Certificate2).Name);
```

<a name="entry-csharp-using-system-security-cryptography-x509certificates-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Security.Cryptography.X509Certificates;
using System;

var subject = new X500DistinguishedName("CN=Example");
Console.WriteLine(subject.Name);
```

<a name="entry-csharp-using-system-security-cryptography-x509certificates-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Security.Cryptography.X509Certificates](https://learn.microsoft.com/dotnet/api/system.security.cryptography.x509certificates?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-cryptography-xml"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml)

<a name="entry-csharp-using-system-security-cryptography-xml-using-systemsecuritycryptographyxml"></a>
## `using System.Security.Cryptography.Xml;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-cryptography-xml-用途"></a>
### 用途

提供 XML 文件的簽章與加密格式。

代表型別 `SignedXml`.

<a name="entry-csharp-using-system-security-cryptography-xml-何時使用"></a>
### 何時使用

XML 簽章涵蓋文件特定部分時，可使用含元素識別碼的 `Reference`。

<a name="entry-csharp-using-system-security-cryptography-xml-引擎中的可用性"></a>
### 引擎中的可用性

- 需要額外的組件參考 `using System.Security.Cryptography.Xml;`
- 組件 `System.Security.Cryptography.Xml.dll`
- 組件將型別轉送到另一個 DLL `System.Security.Cryptography.Pkcs.dll`, `System.Security.Cryptography.Xml.dll`

<a name="entry-csharp-using-system-security-cryptography-xml-簡短範例--cs"></a>
### 簡短範例 · .cs

發行套件中的外部組件範例需要額外的相依性。

```csharp
using System.Security.Cryptography.Xml;

System.Console.WriteLine(typeof(SignedXml).Name);
```

<a name="entry-csharp-using-system-security-cryptography-xml-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Security.Cryptography.Xml;
using System;

var reference = new System.Security.Cryptography.Xml.Reference("#message");
Console.WriteLine(reference.Uri);
```

<a name="entry-csharp-using-system-security-cryptography-xml-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Security.Cryptography.Xml](https://learn.microsoft.com/dotnet/api/system.security.cryptography.xml?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-cryptography"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography)

<a name="entry-csharp-using-system-security-cryptography-using-systemsecuritycryptography"></a>
## `using System.Security.Cryptography;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-cryptography-用途"></a>
### 用途

提供雜湊、安全的隨機值與加密基本操作。

代表型別 `SHA256`.

<a name="entry-csharp-using-system-security-cryptography-何時使用"></a>
### 何時使用

以 `SHA256.HashData` 計算位元組資料的指紋，並與可信來源的預期值比較。

<a name="entry-csharp-using-system-security-cryptography-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Security.Cryptography;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`, `System.Security.Cryptography.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Cryptography.Pkcs.dll`, `System.Security.Cryptography.ProtectedData.dll`, `System.Security.Cryptography.dll`

<a name="entry-csharp-using-system-security-cryptography-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Security.Cryptography;

System.Console.WriteLine(typeof(SHA256).Name);
```

<a name="entry-csharp-using-system-security-cryptography-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Security.Cryptography;
using System;

byte[] digest = SHA256.HashData("sample"u8);
Console.WriteLine(Convert.ToHexString(digest));
```

<a name="entry-csharp-using-system-security-cryptography-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Security.Cryptography](https://learn.microsoft.com/dotnet/api/system.security.cryptography?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-permissions"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions)

<a name="entry-csharp-using-system-security-permissions-using-systemsecuritypermissions"></a>
## `using System.Security.Permissions;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-permissions-用途"></a>
### 用途

包含舊版組件使用的程式碼存取安全性屬性。

代表型別 `SecurityPermissionAttribute`.

<a name="entry-csharp-using-system-security-permissions-何時使用"></a>
### 何時使用

移轉 .NET Framework 時，可搜尋 `SecurityPermissionAttribute` 以找出依賴舊版程式碼存取安全性的程式碼。

<a name="entry-csharp-using-system-security-permissions-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Security.Permissions;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-security-permissions-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Security.Permissions;

System.Console.WriteLine(typeof(SecurityPermissionAttribute).Name);
```

<a name="entry-csharp-using-system-security-permissions-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Security.Permissions;
using System;

#pragma warning disable SYSLIB0003
Console.WriteLine(typeof(SecurityPermissionAttribute).Name);
#pragma warning restore SYSLIB0003
```

<a name="entry-csharp-using-system-security-permissions-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Security.Permissions](https://learn.microsoft.com/dotnet/api/system.security.permissions?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-policy"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy)

<a name="entry-csharp-using-system-security-policy-using-systemsecuritypolicy"></a>
## `using System.Security.Policy;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-policy-用途"></a>
### 用途

包含 .NET Framework 信任原則曾使用的辨識項物件。

代表型別 `Evidence`.

<a name="entry-csharp-using-system-security-policy-何時使用"></a>
### 何時使用

稽核依組件來源做決策的舊版程式碼存取安全性原則時，可檢視 `Evidence`。

<a name="entry-csharp-using-system-security-policy-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Security.Policy;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Security.AccessControl.dll`
- 組件將型別轉送到另一個 DLL `System.Security.AccessControl.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-security-policy-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Security.Policy;

System.Console.WriteLine(typeof(Evidence).Name);
```

<a name="entry-csharp-using-system-security-policy-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Security.Policy;
using System;

Console.WriteLine(typeof(Evidence).Name);
```

<a name="entry-csharp-using-system-security-policy-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Security.Policy](https://learn.microsoft.com/dotnet/api/system.security.policy?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-principal"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal)

<a name="entry-csharp-using-system-security-principal-using-systemsecurityprincipal"></a>
## `using System.Security.Principal;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-principal-用途"></a>
### 用途

表示身分識別、名稱與角色成員資格。

代表型別 `GenericPrincipal`.

<a name="entry-csharp-using-system-security-principal-何時使用"></a>
### 何時使用

身分已驗證而角色清單可信時，可用 `GenericPrincipal.IsInRole` 進行授權檢查。

<a name="entry-csharp-using-system-security-principal-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Security.Principal;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`, `System.Security.Claims.dll`, `System.Security.Principal.Windows.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Claims.dll`, `System.Security.Principal.Windows.dll`

<a name="entry-csharp-using-system-security-principal-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Security.Principal;

System.Console.WriteLine(typeof(GenericPrincipal).Name);
```

<a name="entry-csharp-using-system-security-principal-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Security.Principal;
using System;

var principal = new GenericPrincipal(new GenericIdentity("Example"), new[] { "Reader" });
Console.WriteLine(principal.IsInRole("Reader"));
```

<a name="entry-csharp-using-system-security-principal-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Security.Principal](https://learn.microsoft.com/dotnet/api/system.security.principal?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security)

<a name="entry-csharp-using-system-security-using-systemsecurity"></a>
## `using System.Security;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-用途"></a>
### 用途

包含共用的安全性例外與舊版信任合約。

代表型別 `SecurityException`.

<a name="entry-csharp-using-system-security-何時使用"></a>
### 何時使用

應用程式需要顯示或記錄程式庫回報的存取拒絕時，可攔截 `SecurityException`。

<a name="entry-csharp-using-system-security-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Security;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-security-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Security;

System.Console.WriteLine(typeof(SecurityException).Name);
```

<a name="entry-csharp-using-system-security-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Security;
using System;

var error = new SecurityException("Example access refusal");
Console.WriteLine(error.Message);
```

<a name="entry-csharp-using-system-security-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Security](https://learn.microsoft.com/dotnet/api/system.security?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-servicemodel-syndication"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-servicemodel-syndication) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication)

<a name="entry-csharp-using-system-servicemodel-syndication-using-systemservicemodelsyndication"></a>
## `using System.ServiceModel.Syndication;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-servicemodel-syndication-用途"></a>
### 用途

表示 RSS 與 Atom 摘要及其項目。

代表型別 `SyndicationFeed`.

<a name="entry-csharp-using-system-servicemodel-syndication-何時使用"></a>
### 何時使用

要以 RSS 或 Atom 摘要發布版本更新或公告時，可建立 `SyndicationFeed`。

<a name="entry-csharp-using-system-servicemodel-syndication-引擎中的可用性"></a>
### 引擎中的可用性

- 需要額外的組件參考 `using System.ServiceModel.Syndication;`
- 組件 `System.ServiceModel.Syndication.dll`
- 組件將型別轉送到另一個 DLL `System.ServiceModel.Syndication.dll`

<a name="entry-csharp-using-system-servicemodel-syndication-簡短範例--cs"></a>
### 簡短範例 · .cs

發行套件中的外部組件範例需要額外的相依性。

```csharp
using System.ServiceModel.Syndication;

System.Console.WriteLine(typeof(SyndicationFeed).Name);
```

<a name="entry-csharp-using-system-servicemodel-syndication-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.ServiceModel.Syndication;
using System;

var feed = new SyndicationFeed("Updates", "Example feed", new Uri("https://example.invalid/"));
Console.WriteLine(feed.Title.Text);
```

<a name="entry-csharp-using-system-servicemodel-syndication-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.ServiceModel.Syndication](https://learn.microsoft.com/dotnet/api/system.servicemodel.syndication?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-serviceprocess"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-serviceprocess) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess)

<a name="entry-csharp-using-system-serviceprocess-using-systemserviceprocess"></a>
## `using System.ServiceProcess;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-serviceprocess-用途"></a>
### 用途

查詢 Windows 服務並提供服務控制介面。

代表型別 `ServiceController`.

<a name="entry-csharp-using-system-serviceprocess-何時使用"></a>
### 何時使用

Windows 管理工具需要依系統名稱辨識已安裝的服務時，可使用 `ServiceController`。

<a name="entry-csharp-using-system-serviceprocess-引擎中的可用性"></a>
### 引擎中的可用性

- 需要額外的組件參考 `using System.ServiceProcess;`
- 組件 `System.ServiceProcess.ServiceController.dll`
- 組件將型別轉送到另一個 DLL `System.Security.Permissions.dll`, `System.ServiceProcess.ServiceController.dll`

<a name="entry-csharp-using-system-serviceprocess-簡短範例--cs"></a>
### 簡短範例 · .cs

發行套件中的外部組件範例需要額外的相依性。

```csharp
using System.ServiceProcess;

System.Console.WriteLine(typeof(ServiceController).Name);
```

<a name="entry-csharp-using-system-serviceprocess-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.ServiceProcess;
using System;

using var service = new ServiceController("ExampleService");
Console.WriteLine(service.ServiceName);
```

<a name="entry-csharp-using-system-serviceprocess-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.ServiceProcess](https://learn.microsoft.com/dotnet/api/system.serviceprocess?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-encodings-web"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-encodings-web) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-encodings-web) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web)

<a name="entry-csharp-using-system-text-encodings-web-using-systemtextencodingsweb"></a>
## `using System.Text.Encodings.Web;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-encodings-web-用途"></a>
### 用途

為 HTML、JavaScript 與 URL 跳脫文字。

代表型別 `HtmlEncoder`.

<a name="entry-csharp-using-system-text-encodings-web-何時使用"></a>
### 何時使用

將純文字放入 HTML 時，可用 `HtmlEncoder` 編碼，讓 `<` 等字元顯示為文字。

<a name="entry-csharp-using-system-text-encodings-web-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Text.Encodings.Web;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Text.Encodings.Web.dll`

<a name="entry-csharp-using-system-text-encodings-web-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Text.Encodings.Web;

System.Console.WriteLine(typeof(HtmlEncoder).Name);
```

<a name="entry-csharp-using-system-text-encodings-web-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Text.Encodings.Web;
using System;

Console.WriteLine(HtmlEncoder.Default.Encode("<tag>"));
```

<a name="entry-csharp-using-system-text-encodings-web-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Text.Encodings.Web](https://learn.microsoft.com/dotnet/api/system.text.encodings.web?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json-nodes"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-nodes) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-nodes) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes)

<a name="entry-csharp-using-system-text-json-nodes-using-systemtextjsonnodes"></a>
## `using System.Text.Json.Nodes;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-nodes-用途"></a>
### 用途

提供可局部修改的 JSON 樹狀結構。

代表型別 `JsonObject`.

<a name="entry-csharp-using-system-text-json-nodes-何時使用"></a>
### 何時使用

要先更新記憶體中 JSON 物件的欄位再寫回整個結構時，可使用 `JsonObject`。

<a name="entry-csharp-using-system-text-json-nodes-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Text.Json.Nodes;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-nodes-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Text.Json.Nodes;

System.Console.WriteLine(typeof(JsonObject).Name);
```

<a name="entry-csharp-using-system-text-json-nodes-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Text.Json.Nodes;
using System;

var item = new JsonObject { ["count"] = 3 };
item["count"] = 4;
Console.WriteLine(item["count"]!.GetValue<int>());
```

<a name="entry-csharp-using-system-text-json-nodes-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Text.Json.Nodes](https://learn.microsoft.com/dotnet/api/system.text.json.nodes?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json-schema"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-schema) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-schema) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema)

<a name="entry-csharp-using-system-text-json-schema-using-systemtextjsonschema"></a>
## `using System.Text.Json.Schema;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-schema-用途"></a>
### 用途

匯出描述 .NET 序列化合約的 JSON Schema。

代表型別 `JsonSchemaExporter`.

<a name="entry-csharp-using-system-text-json-schema-何時使用"></a>
### 何時使用

若要依目前的序列化選項記載或驗證型別的 JSON 結構，可使用 `JsonSchemaExporter`。

<a name="entry-csharp-using-system-text-json-schema-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Text.Json.Schema;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-schema-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Text.Json.Schema;

System.Console.WriteLine(typeof(JsonSchemaExporter).Name);
```

<a name="entry-csharp-using-system-text-json-schema-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Text.Json.Schema;
using System;

var options = System.Text.Json.JsonSerializerOptions.Default;
var schema = JsonSchemaExporter.GetJsonSchemaAsNode(options, typeof(int));
Console.WriteLine(schema["type"]);
```

<a name="entry-csharp-using-system-text-json-schema-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Text.Json.Schema](https://learn.microsoft.com/dotnet/api/system.text.json.schema?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json-serialization-metadata"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-serialization-metadata) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-serialization-metadata) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata)

<a name="entry-csharp-using-system-text-json-serialization-metadata-using-systemtextjsonserializationmetadata"></a>
## `using System.Text.Json.Serialization.Metadata;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-serialization-metadata-用途"></a>
### 用途

自訂 JSON 序列化程式透過反映取得的合約。

代表型別 `DefaultJsonTypeInfoResolver`.

<a name="entry-csharp-using-system-text-json-serialization-metadata-何時使用"></a>
### 何時使用

診斷或自訂需要查看 `JsonSerializer` 使用的型別合約時，可使用 `DefaultJsonTypeInfoResolver`。

<a name="entry-csharp-using-system-text-json-serialization-metadata-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Text.Json.Serialization.Metadata;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-serialization-metadata-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Text.Json.Serialization.Metadata;

System.Console.WriteLine(typeof(DefaultJsonTypeInfoResolver).Name);
```

<a name="entry-csharp-using-system-text-json-serialization-metadata-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Text.Json.Serialization.Metadata;
using System;

var resolver = new DefaultJsonTypeInfoResolver();
var options = new System.Text.Json.JsonSerializerOptions { TypeInfoResolver = resolver };
Console.WriteLine(options.GetTypeInfo(typeof(int)).Type.Name);
```

<a name="entry-csharp-using-system-text-json-serialization-metadata-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Text.Json.Serialization.Metadata](https://learn.microsoft.com/dotnet/api/system.text.json.serialization.metadata?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json-serialization"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-serialization) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-serialization) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization)

<a name="entry-csharp-using-system-text-json-serialization-using-systemtextjsonserialization"></a>
## `using System.Text.Json.Serialization;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-serialization-用途"></a>
### 用途

控制 JSON 名稱、轉換器與使用原始碼產生的合約。

代表型別 `JsonPropertyNameAttribute`.

<a name="entry-csharp-using-system-text-json-serialization-何時使用"></a>
### 何時使用

C# 屬性重新命名後仍需保留約定的 JSON 欄位名稱時，可設定 `JsonPropertyName`。

<a name="entry-csharp-using-system-text-json-serialization-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Text.Json.Serialization;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-serialization-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Text.Json.Serialization;

System.Console.WriteLine(typeof(JsonPropertyNameAttribute).Name);
```

<a name="entry-csharp-using-system-text-json-serialization-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Text.Json.Serialization;
using System;

var value = new Reading(3);
Console.WriteLine(System.Text.Json.JsonSerializer.Serialize(value));
record Reading([property: JsonPropertyName("count")] int Count);
```

<a name="entry-csharp-using-system-text-json-serialization-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Text.Json.Serialization](https://learn.microsoft.com/dotnet/api/system.text.json.serialization?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json)

<a name="entry-csharp-using-system-text-json-using-systemtextjson"></a>
## `using System.Text.Json;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-用途"></a>
### 用途

讀取結構化 JSON 並序列化一般 .NET 物件。

代表型別 `JsonDocument`.

<a name="entry-csharp-using-system-text-json-何時使用"></a>
### 何時使用

只需讀取少數 JSON 屬性時，可使用 `JsonDocument`，檢查完畢後再釋放。

<a name="entry-csharp-using-system-text-json-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Text.Json;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Text.Json;

System.Console.WriteLine(typeof(JsonDocument).Name);
```

<a name="entry-csharp-using-system-text-json-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Text.Json;
using System;

using var json = JsonDocument.Parse("""{"count":3}""");
Console.WriteLine(json.RootElement.GetProperty("count").GetInt32());
```

<a name="entry-csharp-using-system-text-json-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Text.Json](https://learn.microsoft.com/dotnet/api/system.text.json?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-unicode"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-unicode) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-unicode) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode)

<a name="entry-csharp-using-system-text-unicode-using-systemtextunicode"></a>
## `using System.Text.Unicode;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-unicode-用途"></a>
### 用途

定義 Unicode 區塊與直接處理 UTF-8 文字的輔助功能。

代表型別 `UnicodeRanges`.

<a name="entry-csharp-using-system-text-unicode-何時使用"></a>
### 何時使用

編碼器需允許基本拉丁字元等特定範圍時，可使用 `UnicodeRanges`。

<a name="entry-csharp-using-system-text-unicode-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Text.Unicode;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`, `System.Text.Encodings.Web.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-text-unicode-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Text.Unicode;

System.Console.WriteLine(typeof(UnicodeRanges).Name);
```

<a name="entry-csharp-using-system-text-unicode-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Text.Unicode;
using System;

Console.WriteLine(UnicodeRanges.BasicLatin.Length);
```

<a name="entry-csharp-using-system-text-unicode-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Text.Unicode](https://learn.microsoft.com/dotnet/api/system.text.unicode?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text)

<a name="entry-csharp-using-system-text-using-systemtext"></a>
## `using System.Text;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-用途"></a>
### 用途

組合和編碼文字，並處理 Unicode 純量值。

代表型別 `StringBuilder`.

<a name="entry-csharp-using-system-text-何時使用"></a>
### 何時使用

以多次附加文字組合報告或記錄，並在迴圈結束後取得最後字串時，可使用 `StringBuilder`。

<a name="entry-csharp-using-system-text-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Text;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Text.Encoding.CodePages.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Text.Encoding.Extensions.dll`

<a name="entry-csharp-using-system-text-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Text;

System.Console.WriteLine(typeof(StringBuilder).Name);
```

<a name="entry-csharp-using-system-text-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Text;
using System;

var text = new StringBuilder();
text.Append("Count = ").Append(3);
Console.WriteLine(text.ToString());
```

<a name="entry-csharp-using-system-text-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Text](https://learn.microsoft.com/dotnet/api/system.text?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-threading-channels"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-channels) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-channels) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels)

<a name="entry-csharp-using-system-threading-channels-using-systemthreadingchannels"></a>
## `using System.Threading.Channels;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-threading-channels-用途"></a>
### 用途

提供有容量上限或無容量上限的非同步生產者與消費者佇列。

代表型別 `Channel`.

<a name="entry-csharp-using-system-threading-channels-何時使用"></a>
### 何時使用

生產者可能比消費者快，而記憶體中的待處理工作數量需要上限時，可使用 `Channel.CreateBounded`。

<a name="entry-csharp-using-system-threading-channels-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Threading.Channels;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Threading.Channels.dll`

<a name="entry-csharp-using-system-threading-channels-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Threading.Channels;

System.Console.WriteLine(typeof(Channel).Name);
```

<a name="entry-csharp-using-system-threading-channels-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Threading.Channels;
using System;

var queue = Channel.CreateBounded<int>(2);
await queue.Writer.WriteAsync(42);
queue.Writer.Complete();
Console.WriteLine(await queue.Reader.ReadAsync());
```

<a name="entry-csharp-using-system-threading-channels-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Threading.Channels](https://learn.microsoft.com/dotnet/api/system.threading.channels?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-threading-tasks-dataflow"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-tasks-dataflow) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-tasks-dataflow) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow)

<a name="entry-csharp-using-system-threading-tasks-dataflow-using-systemthreadingtasksdataflow"></a>
## `using System.Threading.Tasks.Dataflow;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-threading-tasks-dataflow-用途"></a>
### 用途

以可設定的區塊連接非同步處理階段。

代表型別 `BufferBlock<int>`.

<a name="entry-csharp-using-system-threading-tasks-dataflow-何時使用"></a>
### 何時使用

非同步處理階段之間需要暫存等待的中間訊息時，可使用 `BufferBlock<T>`。

<a name="entry-csharp-using-system-threading-tasks-dataflow-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Threading.Tasks.Dataflow;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Threading.Tasks.Dataflow.dll`

<a name="entry-csharp-using-system-threading-tasks-dataflow-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Threading.Tasks.Dataflow;

System.Console.WriteLine(typeof(BufferBlock<int>).Name);
```

<a name="entry-csharp-using-system-threading-tasks-dataflow-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Threading.Tasks.Dataflow;
using System;

var buffer = new BufferBlock<int>();
buffer.Post(42);
Console.WriteLine(await buffer.ReceiveAsync());
buffer.Complete();
```

<a name="entry-csharp-using-system-threading-tasks-dataflow-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Threading.Tasks.Dataflow](https://learn.microsoft.com/dotnet/api/system.threading.tasks.dataflow?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-threading-tasks-sources"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-tasks-sources) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-tasks-sources) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources)

<a name="entry-csharp-using-system-threading-tasks-sources-using-systemthreadingtaskssources"></a>
## `using System.Threading.Tasks.Sources;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-threading-tasks-sources-用途"></a>
### 用途

包含提供 ValueTask 結果及排程其處理的低階來源。

代表型別 `ManualResetValueTaskSourceCore<int>`.

<a name="entry-csharp-using-system-threading-tasks-sources-何時使用"></a>
### 何時使用

實作可重複使用的 `ValueTask` 來源時，請在權杖攜帶 `Version`，待消費者讀取結果後呼叫 `Reset`。

<a name="entry-csharp-using-system-threading-tasks-sources-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Threading.Tasks.Sources;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-threading-tasks-sources-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Threading.Tasks.Sources;

System.Console.WriteLine(typeof(ManualResetValueTaskSourceCore<int>).Name);
```

<a name="entry-csharp-using-system-threading-tasks-sources-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Threading.Tasks.Sources;
using System;

var source = new ManualResetValueTaskSourceCore<int>();
short token = source.Version;
source.SetResult(42);
Console.WriteLine(source.GetResult(token));
```

<a name="entry-csharp-using-system-threading-tasks-sources-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Threading.Tasks.Sources](https://learn.microsoft.com/dotnet/api/system.threading.tasks.sources?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-threading"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-threading) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-threading) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading)

<a name="entry-csharp-using-system-threading-using-systemthreading"></a>
## `using System.Threading;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-threading-用途"></a>
### 用途

提供取消、同步與執行緒協調的基本操作。

代表型別 `CancellationTokenSource`.

<a name="entry-csharp-using-system-threading-何時使用"></a>
### 何時使用

若關閉視窗或按下取消時需停止長時間作業，請傳入 `CancellationTokenSource.Token`。

<a name="entry-csharp-using-system-threading-引擎中的可用性"></a>
### 引擎中的可用性

- 在 .csx 中自動匯入 `using System.Threading;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`, `System.Threading.AccessControl.dll`, `System.Threading.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Threading.Overlapped.dll`, `System.Threading.Thread.dll`, `System.Threading.ThreadPool.dll`, `System.Threading.dll`

<a name="entry-csharp-using-system-threading-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Threading;

System.Console.WriteLine(typeof(CancellationTokenSource).Name);
```

<a name="entry-csharp-using-system-threading-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Threading;
using System;

using var request = new CancellationTokenSource();
request.Cancel();
Console.WriteLine(request.Token.IsCancellationRequested);
```

<a name="entry-csharp-using-system-threading-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Threading](https://learn.microsoft.com/dotnet/api/system.threading?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-timers"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-timers) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-timers) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers)

<a name="entry-csharp-using-system-timers-using-systemtimers"></a>
## `using System.Timers;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-timers-用途"></a>
### 用途

排程計時器在間隔結束時觸發單次或重複事件。

代表型別 `Timer`.

<a name="entry-csharp-using-system-timers-何時使用"></a>
### 何時使用

診斷作業需要在指定間隔後只觸發一次回呼時，請將 `System.Timers.Timer` 設為 `AutoReset = false`。

<a name="entry-csharp-using-system-timers-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Timers;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.ComponentModel.TypeConverter.dll`
- 組件將型別轉送到另一個 DLL `System.ComponentModel.TypeConverter.dll`

<a name="entry-csharp-using-system-timers-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Timers;

System.Console.WriteLine(typeof(Timer).Name);
```

<a name="entry-csharp-using-system-timers-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Timers;
using System;

using var timer = new System.Timers.Timer(250) { AutoReset = false };
Console.WriteLine(timer.Interval);
```

<a name="entry-csharp-using-system-timers-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Timers](https://learn.microsoft.com/dotnet/api/system.timers?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-transactions"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-transactions) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-transactions) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions)

<a name="entry-csharp-using-system-transactions-using-systemtransactions"></a>
## `using System.Transactions;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-transactions-用途"></a>
### 用途

將工作納入同一筆交易，以便一併認可或回復。

代表型別 `TransactionScope`.

<a name="entry-csharp-using-system-transactions-何時使用"></a>
### 何時使用

具交易功能的儲存區中，相關作業需要一併成功時，可使用 `TransactionScope`，成功後再呼叫 `Complete`。

<a name="entry-csharp-using-system-transactions-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Transactions;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Transactions.Local.dll`
- 組件將型別轉送到另一個 DLL `System.Security.Permissions.dll`, `System.Transactions.Local.dll`

<a name="entry-csharp-using-system-transactions-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Transactions;

System.Console.WriteLine(typeof(TransactionScope).Name);
```

<a name="entry-csharp-using-system-transactions-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Transactions;
using System;

using var scope = new TransactionScope();
Console.WriteLine(Transaction.Current != null);
scope.Complete();
```

<a name="entry-csharp-using-system-transactions-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Transactions](https://learn.microsoft.com/dotnet/api/system.transactions?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-web"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-web) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-web) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-web)

<a name="entry-csharp-using-system-web-using-systemweb"></a>
## `using System.Web;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-web-用途"></a>
### 用途

包含編碼 URL、HTML 與查詢字串的 Web 公用功能。

代表型別 `HttpUtility`.

<a name="entry-csharp-using-system-web-何時使用"></a>
### 何時使用

相容性程式碼需要從 URL 查詢字串讀取具名參數時，可使用 `HttpUtility.ParseQueryString`。

<a name="entry-csharp-using-system-web-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Web;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Web.HttpUtility.dll`
- 組件將型別轉送到另一個 DLL `System.Security.Permissions.dll`, `System.Web.HttpUtility.dll`

<a name="entry-csharp-using-system-web-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Web;

System.Console.WriteLine(typeof(HttpUtility).Name);
```

<a name="entry-csharp-using-system-web-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Web;
using System;

var parsed = HttpUtility.ParseQueryString("page=2&sort=asc");
Console.WriteLine(parsed["page"]);
```

<a name="entry-csharp-using-system-web-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Web](https://learn.microsoft.com/dotnet/api/system.web?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-windows-input"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-windows-input) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-windows-input) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input)

<a name="entry-csharp-using-system-windows-input-using-systemwindowsinput"></a>
## `using System.Windows.Input;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-windows-input-用途"></a>
### 用途

定義使用者介面繫結常用的命令合約。

代表型別 `ICommand`.

<a name="entry-csharp-using-system-windows-input-何時使用"></a>
### 何時使用

相容的介面需讓命令透過 `CanExecute` 決定按鈕是否可用時，可將 `ICommand` 繫結至按鈕。

<a name="entry-csharp-using-system-windows-input-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Windows.Input;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.ObjectModel.dll`
- 組件將型別轉送到另一個 DLL `System.ObjectModel.dll`

<a name="entry-csharp-using-system-windows-input-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Windows.Input;

System.Console.WriteLine(typeof(ICommand).Name);
```

<a name="entry-csharp-using-system-windows-input-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Windows.Input;
using System;

ICommand? command = null;
Console.WriteLine(command?.CanExecute(null) ?? false);
```

<a name="entry-csharp-using-system-windows-input-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Windows.Input](https://learn.microsoft.com/dotnet/api/system.windows.input?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-windows-markup"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-windows-markup) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-windows-markup) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup)

<a name="entry-csharp-using-system-windows-markup-using-systemwindowsmarkup"></a>
## `using System.Windows.Markup;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-windows-markup-用途"></a>
### 用途

包含 XAML 工具序列化值時所用的中繼資料。

代表型別 `ValueSerializerAttribute`.

<a name="entry-csharp-using-system-windows-markup-何時使用"></a>
### 何時使用

XAML 工具需要找出特定型別的值轉文字機制時，可檢查 `ValueSerializerAttribute`。

<a name="entry-csharp-using-system-windows-markup-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Windows.Markup;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.ObjectModel.dll`
- 組件將型別轉送到另一個 DLL `System.ObjectModel.dll`

<a name="entry-csharp-using-system-windows-markup-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Windows.Markup;

System.Console.WriteLine(typeof(ValueSerializerAttribute).Name);
```

<a name="entry-csharp-using-system-windows-markup-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Windows.Markup;
using System;

Console.WriteLine(typeof(ValueSerializerAttribute).Name);
```

<a name="entry-csharp-using-system-windows-markup-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Windows.Markup](https://learn.microsoft.com/dotnet/api/system.windows.markup?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-linq"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-linq) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-linq) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq)

<a name="entry-csharp-using-system-xml-linq-using-systemxmllinq"></a>
## `using System.Xml.Linq;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-linq-用途"></a>
### 用途

表示可透過 LINQ 查詢與編輯的 XML 樹狀結構。

代表型別 `XElement`.

<a name="entry-csharp-using-system-xml-linq-何時使用"></a>
### 何時使用

小型 XML 文件可放入記憶體，且呼叫端需要直接存取元素和屬性時，可使用 `XElement`。

<a name="entry-csharp-using-system-xml-linq-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Xml.Linq;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.Xml.Linq.dll`
- 組件將型別轉送到另一個 DLL `System.Private.Xml.Linq.dll`, `System.Xml.XDocument.dll`

<a name="entry-csharp-using-system-xml-linq-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Xml.Linq;

System.Console.WriteLine(typeof(XElement).Name);
```

<a name="entry-csharp-using-system-xml-linq-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Xml.Linq;
using System;

var xml = XElement.Parse("<items><item id='1'/></items>");
Console.WriteLine((int?)xml.Element("item")?.Attribute("id"));
```

<a name="entry-csharp-using-system-xml-linq-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Xml.Linq](https://learn.microsoft.com/dotnet/api/system.xml.linq?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-resolvers"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-resolvers) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-resolvers) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-resolvers) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers)

<a name="entry-csharp-using-system-xml-resolvers-using-systemxmlresolvers"></a>
## `using System.Xml.Resolvers;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-resolvers-用途"></a>
### 用途

從預先載入的資料解析 XML 實體，以明確採用離線處理。

代表型別 `XmlPreloadedResolver`.

<a name="entry-csharp-using-system-xml-resolvers-何時使用"></a>
### 何時使用

需要從預先載入的副本解析已知 XML 資源時，可使用 `XmlPreloadedResolver`，包括離線處理。

<a name="entry-csharp-using-system-xml-resolvers-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Xml.Resolvers;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.Xml.dll`
- 組件將型別轉送到另一個 DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

<a name="entry-csharp-using-system-xml-resolvers-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Xml.Resolvers;

System.Console.WriteLine(typeof(XmlPreloadedResolver).Name);
```

<a name="entry-csharp-using-system-xml-resolvers-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Xml.Resolvers;
using System;

var resolver = new XmlPreloadedResolver(null, XmlKnownDtds.None);
Console.WriteLine(resolver.GetType().Name);
```

<a name="entry-csharp-using-system-xml-resolvers-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Xml.Resolvers](https://learn.microsoft.com/dotnet/api/system.xml.resolvers?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-schema"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-schema) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-schema) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-schema) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema)

<a name="entry-csharp-using-system-xml-schema-using-systemxmlschema"></a>
## `using System.Xml.Schema;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-schema-用途"></a>
### 用途

載入 XSD 並驗證 XML 文件的結構。

代表型別 `XmlSchemaSet`.

<a name="entry-csharp-using-system-xml-schema-何時使用"></a>
### 何時使用

匯入作業需依預先準備的結構描述驗證 XML 時，可將相關 XSD 檔案收集至 `XmlSchemaSet`。

<a name="entry-csharp-using-system-xml-schema-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Xml.Schema;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`
- 組件將型別轉送到另一個 DLL `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XDocument.dll`

<a name="entry-csharp-using-system-xml-schema-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Xml.Schema;

System.Console.WriteLine(typeof(XmlSchemaSet).Name);
```

<a name="entry-csharp-using-system-xml-schema-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Xml.Schema;
using System;

var schemas = new XmlSchemaSet();
Console.WriteLine(schemas.Count);
```

<a name="entry-csharp-using-system-xml-schema-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Xml.Schema](https://learn.microsoft.com/dotnet/api/system.xml.schema?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-serialization"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-serialization) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-serialization) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-serialization) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization)

<a name="entry-csharp-using-system-xml-serialization-using-systemxmlserialization"></a>
## `using System.Xml.Serialization;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-serialization-用途"></a>
### 用途

將公開的 .NET 資料合約對應至 XML 元素與屬性。

代表型別 `XmlSerializer`.

<a name="entry-csharp-using-system-xml-serialization-何時使用"></a>
### 何時使用

用戶端預期 XML 由物件的公開成員或簡單具型別值組成時，可使用 `XmlSerializer`。

<a name="entry-csharp-using-system-xml-serialization-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Xml.Serialization;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.Xml.dll`
- 組件將型別轉送到另一個 DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XmlSerializer.dll`

<a name="entry-csharp-using-system-xml-serialization-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Xml.Serialization;

System.Console.WriteLine(typeof(XmlSerializer).Name);
```

<a name="entry-csharp-using-system-xml-serialization-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Xml.Serialization;
using System;

var serializer = new XmlSerializer(typeof(int));
using var text = new System.IO.StringWriter();
serializer.Serialize(text, 42);
Console.WriteLine(text.ToString());
```

<a name="entry-csharp-using-system-xml-serialization-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Xml.Serialization](https://learn.microsoft.com/dotnet/api/system.xml.serialization?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-xpath"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xpath) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xpath) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xpath) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath)

<a name="entry-csharp-using-system-xml-xpath-using-systemxmlxpath"></a>
## `using System.Xml.XPath;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-xpath-用途"></a>
### 用途

在 XML 上評估路徑運算式並提供巡覽器。

代表型別 `XPathDocument`.

<a name="entry-csharp-using-system-xml-xpath-何時使用"></a>
### 何時使用

若要對結構類似的文件套用相同 XPath 查詢，可使用 `XPathDocument` 與 `CreateNavigator`。

<a name="entry-csharp-using-system-xml-xpath-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Xml.XPath;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.XPath.XDocument.dll`
- 組件將型別轉送到另一個 DLL `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XPath.XDocument.dll`, `System.Xml.XPath.dll`

<a name="entry-csharp-using-system-xml-xpath-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Xml.XPath;

System.Console.WriteLine(typeof(XPathDocument).Name);
```

<a name="entry-csharp-using-system-xml-xpath-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Xml.XPath;
using System;

var doc = new XPathDocument(new System.IO.StringReader("<x><n>42</n></x>"));
Console.WriteLine(doc.CreateNavigator().Evaluate("string(/x/n)"));
```

<a name="entry-csharp-using-system-xml-xpath-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Xml.XPath](https://learn.microsoft.com/dotnet/api/system.xml.xpath?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-xsl-runtime"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl-runtime) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl-runtime) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl-runtime) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime)

<a name="entry-csharp-using-system-xml-xsl-runtime-using-systemxmlxslruntime"></a>
## `using System.Xml.Xsl.Runtime;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-xsl-runtime-用途"></a>
### 用途

包含執行樣式表所產生程式碼的基礎設施。

代表型別 `XmlQueryRuntime`.

<a name="entry-csharp-using-system-xml-xsl-runtime-何時使用"></a>
### 何時使用

診斷已編譯 XSLT 的內部行為時，可檢查 `XmlQueryRuntime`，一般轉換則通常使用 `XslCompiledTransform`。

<a name="entry-csharp-using-system-xml-xsl-runtime-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Xml.Xsl.Runtime;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.Xml.dll`

<a name="entry-csharp-using-system-xml-xsl-runtime-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Xml.Xsl.Runtime;

System.Console.WriteLine(typeof(XmlQueryRuntime).Name);
```

<a name="entry-csharp-using-system-xml-xsl-runtime-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Xml.Xsl.Runtime;
using System;

Console.WriteLine(typeof(XmlQueryRuntime).Namespace);
```

<a name="entry-csharp-using-system-xml-xsl-runtime-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Xml.Xsl.Runtime](https://learn.microsoft.com/dotnet/api/system.xml.xsl.runtime?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-xsl"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl)

<a name="entry-csharp-using-system-xml-xsl-using-systemxmlxsl"></a>
## `using System.Xml.Xsl;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-xsl-用途"></a>
### 用途

設定 XSLT 引數並執行樣式表轉換。

代表型別 `XsltArgumentList`.

<a name="entry-csharp-using-system-xml-xsl-何時使用"></a>
### 何時使用

要為可重複使用的 XSLT 轉換傳入引數，例如指定每份報告的項目上限，可使用 `XsltArgumentList`。

<a name="entry-csharp-using-system-xml-xsl-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Xml.Xsl;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.Xml.dll`
- 組件將型別轉送到另一個 DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

<a name="entry-csharp-using-system-xml-xsl-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Xml.Xsl;

System.Console.WriteLine(typeof(XsltArgumentList).Name);
```

<a name="entry-csharp-using-system-xml-xsl-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Xml.Xsl;
using System;

var arguments = new XsltArgumentList();
arguments.AddParam("limit", "", 5);
Console.WriteLine(arguments.GetParam("limit", ""));
```

<a name="entry-csharp-using-system-xml-xsl-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Xml.Xsl](https://learn.microsoft.com/dotnet/api/system.xml.xsl?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml)

<a name="entry-csharp-using-system-xml-using-systemxml"></a>
## `using System.Xml;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-用途"></a>
### 用途

使用串流讀取器、寫入器及 DOM 讀寫 XML。

代表型別 `XmlReader`.

<a name="entry-csharp-using-system-xml-何時使用"></a>
### 何時使用

需以串流巡覽 XML 並擷取個別元素，無須載入整棵樹狀結構時，可使用 `XmlReader`。

<a name="entry-csharp-using-system-xml-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using System.Xml;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Data.Common.dll`, `System.Private.DataContractSerialization.dll`, `System.Private.Xml.dll`
- 組件將型別轉送到另一個 DLL `System.Data.Common.dll`, `System.Private.DataContractSerialization.dll`, `System.Private.Xml.dll`, `System.Runtime.Serialization.Xml.dll`, `System.Xml.ReaderWriter.dll`

<a name="entry-csharp-using-system-xml-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using System.Xml;

System.Console.WriteLine(typeof(XmlReader).Name);
```

<a name="entry-csharp-using-system-xml-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Xml;
using System;

using var xml = XmlReader.Create(new System.IO.StringReader("<count>42</count>"));
xml.MoveToContent();
Console.WriteLine(xml.ReadElementContentAsInt());
```

<a name="entry-csharp-using-system-xml-相關主題"></a>
### 相關主題

- [Microsoft Learn · System.Xml](https://learn.microsoft.com/dotnet/api/system.xml?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-zlibnative"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative) · [한국어](KO-CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative)

<a name="entry-csharp-using-zlibnative-using-zlibnative"></a>
## `using ZLibNative;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

<a name="entry-csharp-using-zlibnative-用途"></a>
### 用途

為引擎的原生整合程式碼封裝 zlib 壓縮功能。

代表型別 `ZLIBStream`.

<a name="entry-csharp-using-zlibnative-何時使用"></a>
### 何時使用

要診斷用戶端載入的原生壓縮包裝程式，可檢查定義 `ZLIBStream` 的組件。

<a name="entry-csharp-using-zlibnative-引擎中的可用性"></a>
### 引擎中的可用性

- 明確匯入指示詞 `using ZLibNative;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `ClassicUO.Utility.dll`

<a name="entry-csharp-using-zlibnative-簡短範例--cs"></a>
### 簡短範例 · .cs

```csharp
using ZLibNative;

System.Console.WriteLine(typeof(ZLIBStream).Name);
```

<a name="entry-csharp-using-zlibnative-實用範例--cs"></a>
### 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using ZLibNative;
using System;

Console.WriteLine(typeof(ZLIBStream).Assembly.GetName().Name);
```

<a name="entry-csharp-using-zlibnative-相關主題"></a>
### 相關主題

- [UO API](ZH-TW-Runtime-API-Alphabetical-Index)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)


