[Українська](CSharp-Using-System-Text-Unicode) · [Русский](RU-CSharp-Using-System-Text-Unicode) · [English](EN-CSharp-Using-System-Text-Unicode) · [Deutsch](DE-CSharp-Using-System-Text-Unicode) · [Français](FR-CSharp-Using-System-Text-Unicode) · [Italiano](IT-CSharp-Using-System-Text-Unicode) · [Español](ES-CSharp-Using-System-Text-Unicode) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Unicode) · [日本語](JA-CSharp-Using-System-Text-Unicode) · [한국어](KO-CSharp-Using-System-Text-Unicode)

# `using System.Text.Unicode;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

定義 Unicode 區塊與直接處理 UTF-8 文字的輔助功能。

代表型別 `UnicodeRanges`.

## 何時使用

編碼器需允許基本拉丁字元等特定範圍時，可使用 `UnicodeRanges`。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Text.Unicode;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`, `System.Text.Encodings.Web.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`

## 簡短範例 · .cs

```csharp
using System.Text.Unicode;

System.Console.WriteLine(typeof(UnicodeRanges).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Text.Unicode;
using System;

Console.WriteLine(UnicodeRanges.BasicLatin.Length);
```

## 相關主題

- [Microsoft Learn · System.Text.Unicode](https://learn.microsoft.com/dotnet/api/system.text.unicode?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
