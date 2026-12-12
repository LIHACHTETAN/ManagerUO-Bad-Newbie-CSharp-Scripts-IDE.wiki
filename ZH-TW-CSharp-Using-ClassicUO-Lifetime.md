[Українська](CSharp-Using-ClassicUO-Lifetime) · [Русский](RU-CSharp-Using-ClassicUO-Lifetime) · [English](EN-CSharp-Using-ClassicUO-Lifetime) · [Deutsch](DE-CSharp-Using-ClassicUO-Lifetime) · [Français](FR-CSharp-Using-ClassicUO-Lifetime) · [Italiano](IT-CSharp-Using-ClassicUO-Lifetime) · [Español](ES-CSharp-Using-ClassicUO-Lifetime) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Lifetime) · [日本語](JA-CSharp-Using-ClassicUO-Lifetime) · [한국어](KO-CSharp-Using-ClassicUO-Lifetime)

# `using ClassicUO.Lifetime;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

提供共用編輯器執行階段的擁有權與生命週期功能。

代表型別 `SharedRuntimeLifetime`.

## 何時使用

比較目錄識別碼是否指向同一編輯器擁有者。

## 引擎中的可用性

- 明確匯入指示詞 `using ClassicUO.Lifetime;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `ClassicUO.CSharp.dll`

## 簡短範例 · .cs

```csharp
using ClassicUO.Lifetime;

System.Console.WriteLine(typeof(SharedRuntimeLifetime).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using ClassicUO.Lifetime;

Console.WriteLine(SharedRuntimeLifetime.SameCatalogOwner("test", "test"));
```

## 相關主題

- [UO API](ZH-TW-Runtime-API-Alphabetical-Index)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
