[Українська](CSharp-Using-System-Security-Principal) · [Русский](RU-CSharp-Using-System-Security-Principal) · [English](EN-CSharp-Using-System-Security-Principal) · [Deutsch](DE-CSharp-Using-System-Security-Principal) · [Français](FR-CSharp-Using-System-Security-Principal) · [Italiano](IT-CSharp-Using-System-Security-Principal) · [Español](ES-CSharp-Using-System-Security-Principal) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Principal) · [日本語](JA-CSharp-Using-System-Security-Principal) · [한국어](KO-CSharp-Using-System-Security-Principal)

# `using System.Security.Principal;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

表示身分識別、名稱與角色成員資格。

代表型別 `GenericPrincipal`.

## 何時使用

身分已驗證而角色清單可信時，可用 `GenericPrincipal.IsInRole` 進行授權檢查。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Security.Principal;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`, `System.Security.Claims.dll`, `System.Security.Principal.Windows.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Claims.dll`, `System.Security.Principal.Windows.dll`

## 簡短範例 · .cs

```csharp
using System.Security.Principal;

System.Console.WriteLine(typeof(GenericPrincipal).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Security.Principal;
using System;

var principal = new GenericPrincipal(new GenericIdentity("Example"), new[] { "Reader" });
Console.WriteLine(principal.IsInRole("Reader"));
```

## 相關主題

- [Microsoft Learn · System.Security.Principal](https://learn.microsoft.com/dotnet/api/system.security.principal?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
