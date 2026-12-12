[Українська](CSharp-Using-System-Net-Security) · [Русский](RU-CSharp-Using-System-Net-Security) · [English](EN-CSharp-Using-System-Net-Security) · [Deutsch](DE-CSharp-Using-System-Net-Security) · [Français](FR-CSharp-Using-System-Net-Security) · [Italiano](IT-CSharp-Using-System-Net-Security) · [Español](ES-CSharp-Using-System-Net-Security) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Security) · [日本語](JA-CSharp-Using-System-Net-Security) · [한국어](KO-CSharp-Using-System-Net-Security)

# `using System.Net.Security;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

TLS と保護されたストリームの認証を構成します。

代表的な型 `SslClientAuthenticationOptions`.

## 使用する場面

`SslStream` でクライアント側 TLS を直接管理するときは、`SslClientAuthenticationOptions.TargetHost` に想定するサーバーの DNS 名を指定します。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Net.Security;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Net.Primitives.dll`, `System.Net.Security.dll`
- アセンブリが型を別の DLL に転送 `System.Net.Primitives.dll`, `System.Net.Security.dll`

## 短い例 · .cs

```csharp
using System.Net.Security;

System.Console.WriteLine(typeof(SslClientAuthenticationOptions).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Net.Security;
using System;

var options = new SslClientAuthenticationOptions { TargetHost = "example.invalid" };
Console.WriteLine(options.TargetHost);
```

## 関連項目

- [Microsoft Learn · System.Net.Security](https://learn.microsoft.com/dotnet/api/system.net.security?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
