[Українська](CSharp-Using-System-Security-Authentication-ExtendedProtection) · [Русский](RU-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [English](EN-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [Deutsch](DE-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [Français](FR-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [Italiano](IT-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [Español](ES-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [日本語](JA-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [한국어](KO-CSharp-Using-System-Security-Authentication-ExtendedProtection)

# `using System.Security.Authentication.ExtendedProtection;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

チャネルバインディングと拡張認証ポリシーを記述します。

代表的な型 `ExtendedProtectionPolicy`.

## 使用する場面

Windows 統合認証でチャネルバインディングが必要かは `ExtendedProtectionPolicy` で確認します。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Security.Authentication.ExtendedProtection;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.ComponentModel.TypeConverter.dll`, `System.Net.Primitives.dll`, `System.Net.Security.dll`
- アセンブリが型を別の DLL に転送 `System.ComponentModel.TypeConverter.dll`, `System.Net.Primitives.dll`, `System.Net.Security.dll`

## 短い例 · .cs

```csharp
using System.Security.Authentication.ExtendedProtection;

System.Console.WriteLine(typeof(ExtendedProtectionPolicy).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Security.Authentication.ExtendedProtection;
using System;

var policy = new ExtendedProtectionPolicy(PolicyEnforcement.Never);
Console.WriteLine(policy.PolicyEnforcement);
```

## 関連項目

- [Microsoft Learn · System.Security.Authentication.ExtendedProtection](https://learn.microsoft.com/dotnet/api/system.security.authentication.extendedprotection?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
