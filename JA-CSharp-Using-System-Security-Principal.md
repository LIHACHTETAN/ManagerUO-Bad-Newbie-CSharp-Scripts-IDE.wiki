[Українська](CSharp-Using-System-Security-Principal) · [Русский](RU-CSharp-Using-System-Security-Principal) · [English](EN-CSharp-Using-System-Security-Principal) · [Deutsch](DE-CSharp-Using-System-Security-Principal) · [Français](FR-CSharp-Using-System-Security-Principal) · [Italiano](IT-CSharp-Using-System-Security-Principal) · [Español](ES-CSharp-Using-System-Security-Principal) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Principal) · [日本語](JA-CSharp-Using-System-Security-Principal) · [한국어](KO-CSharp-Using-System-Security-Principal)

# `using System.Security.Principal;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

ID、名前、ロールの所属を表します。

代表的な型 `GenericPrincipal`.

## 使用する場面

確認済み ID が信頼できるロールに属するかを承認時に判定するには `GenericPrincipal.IsInRole` を使います。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Security.Principal;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Private.CoreLib.dll`, `System.Security.Claims.dll`, `System.Security.Principal.Windows.dll`
- アセンブリが型を別の DLL に転送 `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Claims.dll`, `System.Security.Principal.Windows.dll`

## 短い例 · .cs

```csharp
using System.Security.Principal;

System.Console.WriteLine(typeof(GenericPrincipal).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Security.Principal;
using System;

var principal = new GenericPrincipal(new GenericIdentity("Example"), new[] { "Reader" });
Console.WriteLine(principal.IsInRole("Reader"));
```

## 関連項目

- [Microsoft Learn · System.Security.Principal](https://learn.microsoft.com/dotnet/api/system.security.principal?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
