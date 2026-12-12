[Українська](CSharp-Using-System-Security-Authentication) · [Русский](RU-CSharp-Using-System-Security-Authentication) · [English](EN-CSharp-Using-System-Security-Authentication) · [Deutsch](DE-CSharp-Using-System-Security-Authentication) · [Français](FR-CSharp-Using-System-Security-Authentication) · [Italiano](IT-CSharp-Using-System-Security-Authentication) · [Español](ES-CSharp-Using-System-Security-Authentication) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Authentication) · [日本語](JA-CSharp-Using-System-Security-Authentication) · [한국어](KO-CSharp-Using-System-Security-Authentication)

# `using System.Security.Authentication;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

認証エラーとプロトコルの識別子を定義します。

代表的な型 `SslProtocols`.

## 使用する場面

TLS のバージョンをプラットフォームのポリシーに従って交渉するには `SslProtocols.None` を使います。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Security.Authentication;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Net.Primitives.dll`, `System.Net.Security.dll`
- アセンブリが型を別の DLL に転送 `System.Net.Primitives.dll`, `System.Net.Security.dll`

## 短い例 · .cs

```csharp
using System.Security.Authentication;

System.Console.WriteLine(typeof(SslProtocols).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Security.Authentication;
using System;

var protocols = SslProtocols.None;
Console.WriteLine(protocols);
```

## 関連項目

- [Microsoft Learn · System.Security.Authentication](https://learn.microsoft.com/dotnet/api/system.security.authentication?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
