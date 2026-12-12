[Українська](CSharp-Using-System-Net-Http) · [Русский](RU-CSharp-Using-System-Net-Http) · [English](EN-CSharp-Using-System-Net-Http) · [Deutsch](DE-CSharp-Using-System-Net-Http) · [Français](FR-CSharp-Using-System-Net-Http) · [Italiano](IT-CSharp-Using-System-Net-Http) · [Español](ES-CSharp-Using-System-Net-Http) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Http) · [日本語](JA-CSharp-Using-System-Net-Http) · [한국어](KO-CSharp-Using-System-Net-Http)

# `using System.Net.Http;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

建立 HTTP 要求並讀取回應，支援取消與串流處理。

代表型別 `HttpClient`.

## 何時使用

要透過重複使用的 `HttpClient` 傳送要求前，可用 `HttpRequestMessage` 指定方法、URL 或標頭。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Net.Http;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Net.Http.dll`
- 組件將型別轉送到另一個 DLL `System.Net.Http.dll`

## 簡短範例 · .cs

```csharp
using System.Net.Http;

System.Console.WriteLine(typeof(HttpClient).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Net.Http;
using System;

using var request = new HttpRequestMessage(HttpMethod.Get, "https://example.invalid/status");
Console.WriteLine(request.Method);
```

## 相關主題

- [Microsoft Learn · System.Net.Http](https://learn.microsoft.com/dotnet/api/system.net.http?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
