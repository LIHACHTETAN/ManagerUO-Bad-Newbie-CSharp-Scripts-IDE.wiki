[Українська](CSharp-Using-MP3Sharp-IO) · [Русский](RU-CSharp-Using-MP3Sharp-IO) · [English](EN-CSharp-Using-MP3Sharp-IO) · [Deutsch](DE-CSharp-Using-MP3Sharp-IO) · [Français](FR-CSharp-Using-MP3Sharp-IO) · [Italiano](IT-CSharp-Using-MP3Sharp-IO) · [Español](ES-CSharp-Using-MP3Sharp-IO) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-IO) · [日本語](JA-CSharp-Using-MP3Sharp-IO) · [한국어](KO-CSharp-Using-MP3Sharp-IO)

# `using MP3Sharp.IO;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

提供 RIFF/WAV 資料與緩衝音訊輸出的輔助功能。

代表型別 `WaveFile`.

## 何時使用

解碼器測試需要將 PCM 存成 RIFF/WAV 以便試聽或比較時，可使用 `WaveFile`。

## 引擎中的可用性

- 明確匯入指示詞 `using MP3Sharp.IO;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `MP3Sharp.dll`

## 簡短範例 · .cs

```csharp
using MP3Sharp.IO;

System.Console.WriteLine(typeof(WaveFile).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using MP3Sharp.IO;
using System;

Console.WriteLine(typeof(WaveFile).BaseType?.Name);
```

## 相關主題

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
