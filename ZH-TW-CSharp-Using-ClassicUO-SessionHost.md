[Українська](CSharp-Using-ClassicUO-SessionHost) · [Русский](RU-CSharp-Using-ClassicUO-SessionHost) · [English](EN-CSharp-Using-ClassicUO-SessionHost) · [Deutsch](DE-CSharp-Using-ClassicUO-SessionHost) · [Français](FR-CSharp-Using-ClassicUO-SessionHost) · [Italiano](IT-CSharp-Using-ClassicUO-SessionHost) · [Español](ES-CSharp-Using-ClassicUO-SessionHost) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-SessionHost) · [日本語](JA-CSharp-Using-ClassicUO-SessionHost) · [한국어](KO-CSharp-Using-ClassicUO-SessionHost)

# `using ClassicUO.SessionHost;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

提供主機工作階段工具的公開進入型別。

代表型別 `SessionTools`.

## 何時使用

確認哪一個處理程序組件提供 SessionTools。

## 引擎中的可用性

- 明確匯入指示詞 `using ClassicUO.SessionHost;`
- 背景工作階段, 離線編輯器
- 組件 `ClassicUO.SessionHost.dll`

## 簡短範例 · .cs

```csharp
using ClassicUO.SessionHost;

System.Console.WriteLine(typeof(SessionTools).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using ClassicUO.SessionHost;

Console.WriteLine(typeof(SessionTools).Assembly.GetName().Name);
```

## 相關主題

- [UO API](ZH-TW-Runtime-API-Alphabetical-Index)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
