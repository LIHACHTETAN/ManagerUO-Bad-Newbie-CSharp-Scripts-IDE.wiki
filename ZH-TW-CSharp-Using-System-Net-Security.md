[Українська](CSharp-Using-System-Net-Security) · [Русский](RU-CSharp-Using-System-Net-Security) · [English](EN-CSharp-Using-System-Net-Security) · [Deutsch](DE-CSharp-Using-System-Net-Security) · [Français](FR-CSharp-Using-System-Net-Security) · [Italiano](IT-CSharp-Using-System-Net-Security) · [Español](ES-CSharp-Using-System-Net-Security) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Security) · [日本語](JA-CSharp-Using-System-Net-Security) · [한국어](KO-CSharp-Using-System-Net-Security)

# `using System.Net.Security;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

設定 TLS 與受保護串流的驗證。

代表型別 `SslClientAuthenticationOptions`.

## 何時使用

應用程式透過 `SslStream` 直接管理用戶端 TLS 時，請在 `SslClientAuthenticationOptions.TargetHost` 設定預期的伺服器 DNS 名稱。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Net.Security;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Net.Primitives.dll`, `System.Net.Security.dll`
- 組件將型別轉送到另一個 DLL `System.Net.Primitives.dll`, `System.Net.Security.dll`

## 簡短範例 · .cs

```csharp
using System.Net.Security;

System.Console.WriteLine(typeof(SslClientAuthenticationOptions).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Net.Security;
using System;

var options = new SslClientAuthenticationOptions { TargetHost = "example.invalid" };
Console.WriteLine(options.TargetHost);
```

## 相關主題

- [Microsoft Learn · System.Net.Security](https://learn.microsoft.com/dotnet/api/system.net.security?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
