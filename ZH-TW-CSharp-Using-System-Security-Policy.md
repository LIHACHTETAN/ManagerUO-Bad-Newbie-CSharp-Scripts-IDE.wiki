[Українська](CSharp-Using-System-Security-Policy) · [Русский](RU-CSharp-Using-System-Security-Policy) · [English](EN-CSharp-Using-System-Security-Policy) · [Deutsch](DE-CSharp-Using-System-Security-Policy) · [Français](FR-CSharp-Using-System-Security-Policy) · [Italiano](IT-CSharp-Using-System-Security-Policy) · [Español](ES-CSharp-Using-System-Security-Policy) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Policy) · [日本語](JA-CSharp-Using-System-Security-Policy) · [한국어](KO-CSharp-Using-System-Security-Policy)

# `using System.Security.Policy;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

包含 .NET Framework 信任原則曾使用的辨識項物件。

代表型別 `Evidence`.

## 何時使用

稽核依組件來源做決策的舊版程式碼存取安全性原則時，可檢視 `Evidence`。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Security.Policy;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Security.AccessControl.dll`
- 組件將型別轉送到另一個 DLL `System.Security.AccessControl.dll`, `System.Security.Permissions.dll`

## 簡短範例 · .cs

```csharp
using System.Security.Policy;

System.Console.WriteLine(typeof(Evidence).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Security.Policy;
using System;

Console.WriteLine(typeof(Evidence).Name);
```

## 相關主題

- [Microsoft Learn · System.Security.Policy](https://learn.microsoft.com/dotnet/api/system.security.policy?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
