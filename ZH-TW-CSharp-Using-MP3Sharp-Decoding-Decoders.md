[Українська](CSharp-Using-MP3Sharp-Decoding-Decoders) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding-Decoders) · [English](EN-CSharp-Using-MP3Sharp-Decoding-Decoders) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding-Decoders) · [Français](FR-CSharp-Using-MP3Sharp-Decoding-Decoders) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding-Decoders) · [Español](ES-CSharp-Using-MP3Sharp-Decoding-Decoders) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding-Decoders) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding-Decoders) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding-Decoders)

# `using MP3Sharp.Decoding.Decoders;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

定義解碼器介面及 MPEG 各層的實作。

代表型別 `IFrameDecoder`.

## 何時使用

要確認特定 MPEG 層使用哪個解碼器，請檢查 `IFrameDecoder` 的實作。

## 引擎中的可用性

- 明確匯入指示詞 `using MP3Sharp.Decoding.Decoders;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `MP3Sharp.dll`

## 簡短範例 · .cs

```csharp
using MP3Sharp.Decoding.Decoders;

System.Console.WriteLine(typeof(IFrameDecoder).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using MP3Sharp.Decoding.Decoders;
using System;

Console.WriteLine(typeof(IFrameDecoder).IsAssignableFrom(typeof(LayerIDecoder)));
```

## 相關主題

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
