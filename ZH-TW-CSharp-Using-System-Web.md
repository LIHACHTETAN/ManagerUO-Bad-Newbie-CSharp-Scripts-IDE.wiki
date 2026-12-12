[Українська](CSharp-Using-System-Web) · [Русский](RU-CSharp-Using-System-Web) · [English](EN-CSharp-Using-System-Web) · [Deutsch](DE-CSharp-Using-System-Web) · [Français](FR-CSharp-Using-System-Web) · [Italiano](IT-CSharp-Using-System-Web) · [Español](ES-CSharp-Using-System-Web) · [繁體中文](ZH-TW-CSharp-Using-System-Web) · [日本語](JA-CSharp-Using-System-Web) · [한국어](KO-CSharp-Using-System-Web)

# `using System.Web;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

包含編碼 URL、HTML 與查詢字串的 Web 公用功能。

代表型別 `HttpUtility`.

## 何時使用

相容性程式碼需要從 URL 查詢字串讀取具名參數時，可使用 `HttpUtility.ParseQueryString`。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Web;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Web.HttpUtility.dll`
- 組件將型別轉送到另一個 DLL `System.Security.Permissions.dll`, `System.Web.HttpUtility.dll`

## 簡短範例 · .cs

```csharp
using System.Web;

System.Console.WriteLine(typeof(HttpUtility).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Web;
using System;

var parsed = HttpUtility.ParseQueryString("page=2&sort=asc");
Console.WriteLine(parsed["page"]);
```

## 相關主題

- [Microsoft Learn · System.Web](https://learn.microsoft.com/dotnet/api/system.web?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
