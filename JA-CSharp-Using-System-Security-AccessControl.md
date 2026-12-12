[Українська](CSharp-Using-System-Security-AccessControl) · [Русский](RU-CSharp-Using-System-Security-AccessControl) · [English](EN-CSharp-Using-System-Security-AccessControl) · [Deutsch](DE-CSharp-Using-System-Security-AccessControl) · [Français](FR-CSharp-Using-System-Security-AccessControl) · [Italiano](IT-CSharp-Using-System-Security-AccessControl) · [Español](ES-CSharp-Using-System-Security-AccessControl) · [繁體中文](ZH-TW-CSharp-Using-System-Security-AccessControl) · [日本語](JA-CSharp-Using-System-Security-AccessControl) · [한국어](KO-CSharp-Using-System-Security-AccessControl)

# `using System.Security.AccessControl;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

Windows のアクセス制御リスト、ルール、アクセス権を表します。

代表的な型 `AccessControlType`.

## 使用する場面

Windows のアクセスルールで特定のアカウントを許可または拒否するときは `AccessControlType` を選びます。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Security.AccessControl;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `Microsoft.Win32.Registry.dll`, `System.IO.FileSystem.AccessControl.dll`, `System.Security.AccessControl.dll`, `System.Threading.AccessControl.dll`
- アセンブリが型を別の DLL に転送 `Microsoft.Win32.Registry.dll`, `System.IO.FileSystem.AccessControl.dll`, `System.Security.AccessControl.dll`, `System.Threading.AccessControl.dll`

## 短い例 · .cs

```csharp
using System.Security.AccessControl;

System.Console.WriteLine(typeof(AccessControlType).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Security.AccessControl;
using System;

var access = AccessControlType.Allow;
Console.WriteLine(access);
```

## 関連項目

- [Microsoft Learn · System.Security.AccessControl](https://learn.microsoft.com/dotnet/api/system.security.accesscontrol?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
