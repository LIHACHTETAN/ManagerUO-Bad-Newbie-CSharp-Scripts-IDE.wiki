[Українська](CSharp-Using-System-Collections-Specialized) · [Русский](RU-CSharp-Using-System-Collections-Specialized) · [English](EN-CSharp-Using-System-Collections-Specialized) · [Deutsch](DE-CSharp-Using-System-Collections-Specialized) · [Français](FR-CSharp-Using-System-Collections-Specialized) · [Italiano](IT-CSharp-Using-System-Collections-Specialized) · [Español](ES-CSharp-Using-System-Collections-Specialized) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-Specialized) · [日本語](JA-CSharp-Using-System-Collections-Specialized) · [한국어](KO-CSharp-Using-System-Collections-Specialized)

# `using System.Collections.Specialized;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

提供特化的清單與鍵值集合。

代表型別 `NameValueCollection`.

## 何時使用

舊有設定中一個鍵有多個值時，可用 NameValueCollection 讀取。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Collections.Specialized;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Collections.NonGeneric.dll`, `System.Collections.Specialized.dll`, `System.ObjectModel.dll`
- 組件將型別轉送到另一個 DLL `System.Collections.NonGeneric.dll`, `System.Collections.Specialized.dll`, `System.ObjectModel.dll`

## 簡短範例 · .cs

```csharp
using System.Collections.Specialized;

System.Console.WriteLine(typeof(NameValueCollection).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.Collections.Specialized;

var options = new NameValueCollection();
options.Add("filter", "ore");
options.Add("filter", "wood");
Console.WriteLine(string.Join(", ", options.GetValues("filter")!));
```

## 相關主題

- [Microsoft Learn · System.Collections.Specialized](https://learn.microsoft.com/dotnet/api/system.collections.specialized?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.specialized?view=net-10.0`
