[Українська](CSharp-Using-System-Security-Permissions) · [Русский](RU-CSharp-Using-System-Security-Permissions) · [English](EN-CSharp-Using-System-Security-Permissions) · [Deutsch](DE-CSharp-Using-System-Security-Permissions) · [Français](FR-CSharp-Using-System-Security-Permissions) · [Italiano](IT-CSharp-Using-System-Security-Permissions) · [Español](ES-CSharp-Using-System-Security-Permissions) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Permissions) · [日本語](JA-CSharp-Using-System-Security-Permissions) · [한국어](KO-CSharp-Using-System-Security-Permissions)

# `using System.Security.Permissions;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

包含舊版組件使用的程式碼存取安全性屬性。

代表型別 `SecurityPermissionAttribute`.

## 何時使用

移轉 .NET Framework 時，可搜尋 `SecurityPermissionAttribute` 以找出依賴舊版程式碼存取安全性的程式碼。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Security.Permissions;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

## 簡短範例 · .cs

```csharp
using System.Security.Permissions;

System.Console.WriteLine(typeof(SecurityPermissionAttribute).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Security.Permissions;
using System;

#pragma warning disable SYSLIB0003
Console.WriteLine(typeof(SecurityPermissionAttribute).Name);
#pragma warning restore SYSLIB0003
```

## 相關主題

- [Microsoft Learn · System.Security.Permissions](https://learn.microsoft.com/dotnet/api/system.security.permissions?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
