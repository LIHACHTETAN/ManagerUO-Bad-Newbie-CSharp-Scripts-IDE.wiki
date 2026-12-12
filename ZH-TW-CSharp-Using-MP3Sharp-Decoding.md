[Українська](CSharp-Using-MP3Sharp-Decoding) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding) · [English](EN-CSharp-Using-MP3Sharp-Decoding) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding) · [Français](FR-CSharp-Using-MP3Sharp-Decoding) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding) · [Español](ES-CSharp-Using-MP3Sharp-Decoding) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding)

# `using MP3Sharp.Decoding;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

包含 MP3 位元串流讀取器、解碼器及影格中繼資料。

代表型別 `Decoder`.

## 何時使用

要把讀取或解碼問題縮小到已知的 MP3 畫格，可用該畫格測試 `Decoder`。

## 引擎中的可用性

- 明確匯入指示詞 `using MP3Sharp.Decoding;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `MP3Sharp.dll`

## 簡短範例 · .cs

```csharp
using MP3Sharp.Decoding;

System.Console.WriteLine(typeof(Decoder).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using MP3Sharp.Decoding;
using System;

Console.WriteLine(typeof(Decoder).GetConstructors().Length);
```

## 相關主題

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
