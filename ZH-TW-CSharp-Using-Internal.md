[Українська](CSharp-Using-Internal) · [Русский](RU-CSharp-Using-Internal) · [English](EN-CSharp-Using-Internal) · [Deutsch](DE-CSharp-Using-Internal) · [Français](FR-CSharp-Using-Internal) · [Italiano](IT-CSharp-Using-Internal) · [Español](ES-CSharp-Using-Internal) · [繁體中文](ZH-TW-CSharp-Using-Internal) · [日本語](JA-CSharp-Using-Internal) · [한국어](KO-CSharp-Using-Internal)

# `using Internal;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

包含 CLR 實作內部使用的主控台功能。

代表型別 `Internal.Console`.

## 何時使用

追查 CLR 相依性時，可檢查宣告 `Internal.Console` 的組件。應用程式的主控台輸出可用 `System.Console`。

## 引擎中的可用性

- 明確匯入指示詞 `using Internal;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`

## 簡短範例 · .cs

```csharp
using Internal;

System.Console.WriteLine(typeof(Internal.Console).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using Internal;
using System;

System.Console.WriteLine(typeof(Internal.Console).Assembly.GetName().Name);
```

## 相關主題

- [Microsoft Learn · .NET 10](https://learn.microsoft.com/dotnet/api/?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
