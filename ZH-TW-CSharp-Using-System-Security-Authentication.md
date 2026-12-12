[Українська](CSharp-Using-System-Security-Authentication) · [Русский](RU-CSharp-Using-System-Security-Authentication) · [English](EN-CSharp-Using-System-Security-Authentication) · [Deutsch](DE-CSharp-Using-System-Security-Authentication) · [Français](FR-CSharp-Using-System-Security-Authentication) · [Italiano](IT-CSharp-Using-System-Security-Authentication) · [Español](ES-CSharp-Using-System-Security-Authentication) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Authentication) · [日本語](JA-CSharp-Using-System-Security-Authentication) · [한국어](KO-CSharp-Using-System-Security-Authentication)

# `using System.Security.Authentication;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

定義驗證錯誤與通訊協定識別碼。

代表型別 `SslProtocols`.

## 何時使用

若要由平台依原則協商 TLS 版本，可使用 `SslProtocols.None`。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Security.Authentication;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Net.Primitives.dll`, `System.Net.Security.dll`
- 組件將型別轉送到另一個 DLL `System.Net.Primitives.dll`, `System.Net.Security.dll`

## 簡短範例 · .cs

```csharp
using System.Security.Authentication;

System.Console.WriteLine(typeof(SslProtocols).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Security.Authentication;
using System;

var protocols = SslProtocols.None;
Console.WriteLine(protocols);
```

## 相關主題

- [Microsoft Learn · System.Security.Authentication](https://learn.microsoft.com/dotnet/api/system.security.authentication?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
