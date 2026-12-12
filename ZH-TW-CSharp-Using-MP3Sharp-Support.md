[Українська](CSharp-Using-MP3Sharp-Support) · [Русский](RU-CSharp-Using-MP3Sharp-Support) · [English](EN-CSharp-Using-MP3Sharp-Support) · [Deutsch](DE-CSharp-Using-MP3Sharp-Support) · [Français](FR-CSharp-Using-MP3Sharp-Support) · [Italiano](IT-CSharp-Using-MP3Sharp-Support) · [Español](ES-CSharp-Using-MP3Sharp-Support) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Support) · [日本語](JA-CSharp-Using-MP3Sharp-Support) · [한국어](KO-CSharp-Using-MP3Sharp-Support)

# `using MP3Sharp.Support;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

包含 MP3 解碼器實作所使用的相容性輔助功能。

代表型別 `SupportClass`.

## 何時使用

維護仍使用相容性方法的 MP3 解碼器移植程式碼時，可查閱 `SupportClass`。

## 引擎中的可用性

- 明確匯入指示詞 `using MP3Sharp.Support;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `MP3Sharp.dll`

## 簡短範例 · .cs

```csharp
using MP3Sharp.Support;

System.Console.WriteLine(typeof(SupportClass).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using MP3Sharp.Support;
using System;

Console.WriteLine(typeof(SupportClass).Assembly.GetName().Name);
```

## 相關主題

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
