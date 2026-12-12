[Українська](CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [English](EN-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Français](FR-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Español](ES-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII)

# `using MP3Sharp.Decoding.Decoders.LayerIII;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

定義 MPEG Layer III 音訊粒及比例因子的中繼資料。

代表型別 `GranuleInfo`.

## 何時使用

偵錯 MPEG Layer III 時，可用 `GranuleInfo` 比較指定畫格與聲道的粒度中繼資料。

## 引擎中的可用性

- 明確匯入指示詞 `using MP3Sharp.Decoding.Decoders.LayerIII;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `MP3Sharp.dll`

## 簡短範例 · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerIII;

System.Console.WriteLine(typeof(GranuleInfo).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using MP3Sharp.Decoding.Decoders.LayerIII;
using System;

Console.WriteLine(typeof(GranuleInfo).GetFields().Length);
```

## 相關主題

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
