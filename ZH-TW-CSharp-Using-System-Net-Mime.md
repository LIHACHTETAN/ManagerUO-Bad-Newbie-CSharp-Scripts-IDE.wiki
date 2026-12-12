[Українська](CSharp-Using-System-Net-Mime) · [Русский](RU-CSharp-Using-System-Net-Mime) · [English](EN-CSharp-Using-System-Net-Mime) · [Deutsch](DE-CSharp-Using-System-Net-Mime) · [Français](FR-CSharp-Using-System-Net-Mime) · [Italiano](IT-CSharp-Using-System-Net-Mime) · [Español](ES-CSharp-Using-System-Net-Mime) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Mime) · [日本語](JA-CSharp-Using-System-Net-Mime) · [한국어](KO-CSharp-Using-System-Net-Mime)

# `using System.Net.Mime;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

描述 MIME 內容類型、附件呈現方式與傳輸編碼。

代表型別 `ContentType`.

## 何時使用

可用 `ContentType` 剖析文字附件的 MIME 宣告，並另外保留 `charset` 值。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Net.Mime;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Net.Mail.dll`
- 組件將型別轉送到另一個 DLL `System.Net.Mail.dll`

## 簡短範例 · .cs

```csharp
using System.Net.Mime;

System.Console.WriteLine(typeof(ContentType).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Net.Mime;
using System;

var mime = new ContentType("text/plain; charset=utf-8");
Console.WriteLine(mime.MediaType);
```

## 相關主題

- [Microsoft Learn · System.Net.Mime](https://learn.microsoft.com/dotnet/api/system.net.mime?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
