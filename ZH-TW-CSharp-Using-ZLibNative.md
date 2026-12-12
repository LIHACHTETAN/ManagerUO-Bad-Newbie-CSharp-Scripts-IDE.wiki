[Українська](CSharp-Using-ZLibNative) · [Русский](RU-CSharp-Using-ZLibNative) · [English](EN-CSharp-Using-ZLibNative) · [Deutsch](DE-CSharp-Using-ZLibNative) · [Français](FR-CSharp-Using-ZLibNative) · [Italiano](IT-CSharp-Using-ZLibNative) · [Español](ES-CSharp-Using-ZLibNative) · [繁體中文](ZH-TW-CSharp-Using-ZLibNative) · [日本語](JA-CSharp-Using-ZLibNative) · [한국어](KO-CSharp-Using-ZLibNative)

# `using ZLibNative;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

為引擎的原生整合程式碼封裝 zlib 壓縮功能。

代表型別 `ZLIBStream`.

## 何時使用

要診斷用戶端載入的原生壓縮包裝程式，可檢查定義 `ZLIBStream` 的組件。

## 引擎中的可用性

- 明確匯入指示詞 `using ZLibNative;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `ClassicUO.Utility.dll`

## 簡短範例 · .cs

```csharp
using ZLibNative;

System.Console.WriteLine(typeof(ZLIBStream).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using ZLibNative;
using System;

Console.WriteLine(typeof(ZLIBStream).Assembly.GetName().Name);
```

## 相關主題

- [UO API](ZH-TW-Runtime-API-Alphabetical-Index)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
