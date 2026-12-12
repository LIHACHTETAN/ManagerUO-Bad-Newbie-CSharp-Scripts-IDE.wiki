[Українська](CSharp-Using-System-Net-Cache) · [Русский](RU-CSharp-Using-System-Net-Cache) · [English](EN-CSharp-Using-System-Net-Cache) · [Deutsch](DE-CSharp-Using-System-Net-Cache) · [Français](FR-CSharp-Using-System-Net-Cache) · [Italiano](IT-CSharp-Using-System-Net-Cache) · [Español](ES-CSharp-Using-System-Net-Cache) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Cache) · [日本語](JA-CSharp-Using-System-Net-Cache) · [한국어](KO-CSharp-Using-System-Net-Cache)

# `using System.Net.Cache;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

包含舊版 WebRequest API 的快取原則。

代表型別 `HttpRequestCachePolicy`.

## 何時使用

診斷舊版 `WebRequest` 整合中資源何時重新載入時，可使用 `HttpRequestCachePolicy`。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Net.Cache;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Net.Primitives.dll`, `System.Net.Requests.dll`
- 組件將型別轉送到另一個 DLL `System.Net.Primitives.dll`, `System.Net.Requests.dll`

## 簡短範例 · .cs

```csharp
using System.Net.Cache;

System.Console.WriteLine(typeof(HttpRequestCachePolicy).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Net.Cache;
using System;

var policy = new HttpRequestCachePolicy(HttpRequestCacheLevel.Reload);
Console.WriteLine(policy.Level);
```

## 相關主題

- [Microsoft Learn · System.Net.Cache](https://learn.microsoft.com/dotnet/api/system.net.cache?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
