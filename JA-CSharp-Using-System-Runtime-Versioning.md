[Українська](CSharp-Using-System-Runtime-Versioning) · [Русский](RU-CSharp-Using-System-Runtime-Versioning) · [English](EN-CSharp-Using-System-Runtime-Versioning) · [Deutsch](DE-CSharp-Using-System-Runtime-Versioning) · [Français](FR-CSharp-Using-System-Runtime-Versioning) · [Italiano](IT-CSharp-Using-System-Runtime-Versioning) · [Español](ES-CSharp-Using-System-Runtime-Versioning) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Versioning) · [日本語](JA-CSharp-Using-System-Runtime-Versioning) · [한국어](KO-CSharp-Using-System-Runtime-Versioning)

# `using System.Runtime.Versioning;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

ターゲットフレームワーク、プラットフォーム、互換性要件を示します。

代表的な型 `TargetFrameworkAttribute`.

## 使用する場面

アセンブリのメタデータから対象フレームワークの種類とバージョンを読むには `FrameworkName` を使います。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Runtime.Versioning;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Private.CoreLib.dll`
- アセンブリが型を別の DLL に転送 `System.Private.CoreLib.dll`, `System.Runtime.dll`

## 短い例 · .cs

```csharp
using System.Runtime.Versioning;

System.Console.WriteLine(typeof(TargetFrameworkAttribute).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Runtime.Versioning;
using System;

var framework = new FrameworkName(".NETCoreApp,Version=v10.0");
Console.WriteLine(framework.Version.Major);
```

## 関連項目

- [Microsoft Learn · System.Runtime.Versioning](https://learn.microsoft.com/dotnet/api/system.runtime.versioning?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
