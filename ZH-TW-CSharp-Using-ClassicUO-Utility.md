[Українська](CSharp-Using-ClassicUO-Utility) · [Русский](RU-CSharp-Using-ClassicUO-Utility) · [English](EN-CSharp-Using-ClassicUO-Utility) · [Deutsch](DE-CSharp-Using-ClassicUO-Utility) · [Français](FR-CSharp-Using-ClassicUO-Utility) · [Italiano](IT-CSharp-Using-ClassicUO-Utility) · [Español](ES-CSharp-Using-ClassicUO-Utility) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Utility) · [日本語](JA-CSharp-Using-ClassicUO-Utility) · [한국어](KO-CSharp-Using-ClassicUO-Utility)

# `using ClassicUO.Utility;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

提供用戶端版本、文字、色彩與記憶體的共用功能。

代表型別 `ClientVersion`.

## 何時使用

工具支援多種用戶端格式時，用來檢查版本識別碼。

## 引擎中的可用性

- 明確匯入指示詞 `using ClassicUO.Utility;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `ClassicUO.Utility.dll`

## 簡短範例 · .cs

```csharp
using ClassicUO.Utility;

System.Console.WriteLine(typeof(ClientVersion).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using ClassicUO.Utility;

Console.WriteLine(Enum.GetNames<ClientVersion>().Length);
```

## 相關主題

- [UO API](ZH-TW-Runtime-API-Alphabetical-Index)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
