[Українська](CSharp-Using-System-Security-Claims) · [Русский](RU-CSharp-Using-System-Security-Claims) · [English](EN-CSharp-Using-System-Security-Claims) · [Deutsch](DE-CSharp-Using-System-Security-Claims) · [Français](FR-CSharp-Using-System-Security-Claims) · [Italiano](IT-CSharp-Using-System-Security-Claims) · [Español](ES-CSharp-Using-System-Security-Claims) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Claims) · [日本語](JA-CSharp-Using-System-Security-Claims) · [한국어](KO-CSharp-Using-System-Security-Claims)

# `using System.Security.Claims;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

表示授權判斷所需的宣告、身分識別及安全性主體。

代表型別 `Claim`.

## 何時使用

驗證成功後，可使用 `Claim` 和 `ClaimsIdentity` 攜帶已驗證的姓名或其他使用者屬性。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Security.Claims;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Security.Claims.dll`
- 組件將型別轉送到另一個 DLL `System.Security.Claims.dll`

## 簡短範例 · .cs

```csharp
using System.Security.Claims;

System.Console.WriteLine(typeof(Claim).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Security.Claims;
using System;

var identity = new ClaimsIdentity(new[] { new Claim(ClaimTypes.Name, "Example") }, "Demo");
Console.WriteLine(identity.Name);
```

## 相關主題

- [Microsoft Learn · System.Security.Claims](https://learn.microsoft.com/dotnet/api/system.security.claims?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
