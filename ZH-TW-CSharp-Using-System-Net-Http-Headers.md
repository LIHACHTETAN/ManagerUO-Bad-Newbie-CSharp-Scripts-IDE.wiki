[Українська](CSharp-Using-System-Net-Http-Headers) · [Русский](RU-CSharp-Using-System-Net-Http-Headers) · [English](EN-CSharp-Using-System-Net-Http-Headers) · [Deutsch](DE-CSharp-Using-System-Net-Http-Headers) · [Français](FR-CSharp-Using-System-Net-Http-Headers) · [Italiano](IT-CSharp-Using-System-Net-Http-Headers) · [Español](ES-CSharp-Using-System-Net-Http-Headers) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Http-Headers) · [日本語](JA-CSharp-Using-System-Net-Http-Headers) · [한국어](KO-CSharp-Using-System-Net-Http-Headers)

# `using System.Net.Http.Headers;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

剖析並格式化具型別的 HTTP 標頭。

代表型別 `MediaTypeHeaderValue`.

## 何時使用

可使用 `MediaTypeHeaderValue` 分別讀取收到的 `Content-Type` 標頭中的媒體類型與字元編碼。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Net.Http.Headers;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Net.Http.dll`
- 組件將型別轉送到另一個 DLL `System.Net.Http.dll`

## 簡短範例 · .cs

```csharp
using System.Net.Http.Headers;

System.Console.WriteLine(typeof(MediaTypeHeaderValue).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Net.Http.Headers;
using System;

var type = MediaTypeHeaderValue.Parse("application/json; charset=utf-8");
Console.WriteLine(type.CharSet);
```

## 相關主題

- [Microsoft Learn · System.Net.Http.Headers](https://learn.microsoft.com/dotnet/api/system.net.http.headers?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
