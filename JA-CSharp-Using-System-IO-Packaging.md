[Українська](CSharp-Using-System-IO-Packaging) · [Русский](RU-CSharp-Using-System-IO-Packaging) · [English](EN-CSharp-Using-System-IO-Packaging) · [Deutsch](DE-CSharp-Using-System-IO-Packaging) · [Français](FR-CSharp-Using-System-IO-Packaging) · [Italiano](IT-CSharp-Using-System-IO-Packaging) · [Español](ES-CSharp-Using-System-IO-Packaging) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Packaging) · [日本語](JA-CSharp-Using-System-IO-Packaging) · [한국어](KO-CSharp-Using-System-IO-Packaging)

# `using System.IO.Packaging;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

Open XML コンテナーなど、パーツとリレーションシップで構成されるパッケージを読み書きします。

代表的な型 `Package`.

## 使用する場面

Open XML ドキュメントのパーツ同士のリレーションシップを見つけたり作成したりするには、`Package` を使います。

## エンジンでの利用可否

- 追加のアセンブリ参照が必要 `using System.IO.Packaging;`
- アセンブリ `System.IO.Packaging.dll`
- アセンブリが型を別の DLL に転送 `System.IO.Packaging.dll`

## 短い例 · .cs

外部アセンブリを使う例には、配布構成に追加の依存関係が必要です。

```csharp
using System.IO.Packaging;

System.Console.WriteLine(typeof(Package).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.IO.Packaging;
using System;
using System.Linq;

using var contents = new System.IO.MemoryStream();
using var package = Package.Open(contents, System.IO.FileMode.Create);
Console.WriteLine(package.GetParts().Count());
```

## 関連項目

- [Microsoft Learn · System.IO.Packaging](https://learn.microsoft.com/dotnet/api/system.io.packaging?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
