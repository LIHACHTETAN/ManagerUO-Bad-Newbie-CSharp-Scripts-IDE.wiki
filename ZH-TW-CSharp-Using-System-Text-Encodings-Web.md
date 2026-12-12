[Українська](CSharp-Using-System-Text-Encodings-Web) · [Русский](RU-CSharp-Using-System-Text-Encodings-Web) · [English](EN-CSharp-Using-System-Text-Encodings-Web) · [Deutsch](DE-CSharp-Using-System-Text-Encodings-Web) · [Français](FR-CSharp-Using-System-Text-Encodings-Web) · [Italiano](IT-CSharp-Using-System-Text-Encodings-Web) · [Español](ES-CSharp-Using-System-Text-Encodings-Web) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Encodings-Web) · [日本語](JA-CSharp-Using-System-Text-Encodings-Web) · [한국어](KO-CSharp-Using-System-Text-Encodings-Web)

# `using System.Text.Encodings.Web;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

為 HTML、JavaScript 與 URL 跳脫文字。

代表型別 `HtmlEncoder`.

## 何時使用

將純文字放入 HTML 時，可用 `HtmlEncoder` 編碼，讓 `<` 等字元顯示為文字。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Text.Encodings.Web;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Text.Encodings.Web.dll`

## 簡短範例 · .cs

```csharp
using System.Text.Encodings.Web;

System.Console.WriteLine(typeof(HtmlEncoder).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Text.Encodings.Web;
using System;

Console.WriteLine(HtmlEncoder.Default.Encode("<tag>"));
```

## 相關主題

- [Microsoft Learn · System.Text.Encodings.Web](https://learn.microsoft.com/dotnet/api/system.text.encodings.web?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
