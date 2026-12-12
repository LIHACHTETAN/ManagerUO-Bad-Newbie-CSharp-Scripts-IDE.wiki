[Українська](CSharp-Using-System-Drawing-Configuration) · [Русский](RU-CSharp-Using-System-Drawing-Configuration) · [English](EN-CSharp-Using-System-Drawing-Configuration) · [Deutsch](DE-CSharp-Using-System-Drawing-Configuration) · [Français](FR-CSharp-Using-System-Drawing-Configuration) · [Italiano](IT-CSharp-Using-System-Drawing-Configuration) · [Español](ES-CSharp-Using-System-Drawing-Configuration) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Configuration) · [日本語](JA-CSharp-Using-System-Drawing-Configuration) · [한국어](KO-CSharp-Using-System-Drawing-Configuration)

# `using System.Drawing.Configuration;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

従来の System.Drawing 構成メタデータです。

代表的な型 `SystemDrawingSection`.

## 使用する場面

.NET Framework アプリの移植時に古い描画設定を特定し、必要な参照を確認します。

## エンジンでの利用可否

- 追加のアセンブリ参照が必要 `using System.Drawing.Configuration;`
- アセンブリ `System.Configuration.ConfigurationManager.dll`
- アセンブリが型を別の DLL に転送 `System.Configuration.ConfigurationManager.dll`

## 短い例 · .cs

外部アセンブリを使う例には、配布構成に追加の依存関係が必要です。

```csharp
using System.Drawing.Configuration;

System.Console.WriteLine(typeof(SystemDrawingSection).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using System.Drawing.Configuration;

Console.WriteLine(typeof(SystemDrawingSection).FullName);
```

## 関連項目

- [Microsoft Learn · System.Drawing.Configuration](https://learn.microsoft.com/dotnet/api/system.drawing.configuration?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.configuration?view=dotnet-plat-ext-10.0`
