[Українська](CSharp-Using-System-Configuration-Internal) · [Русский](RU-CSharp-Using-System-Configuration-Internal) · [English](EN-CSharp-Using-System-Configuration-Internal) · [Deutsch](DE-CSharp-Using-System-Configuration-Internal) · [Français](FR-CSharp-Using-System-Configuration-Internal) · [Italiano](IT-CSharp-Using-System-Configuration-Internal) · [Español](ES-CSharp-Using-System-Configuration-Internal) · [繁體中文](ZH-TW-CSharp-Using-System-Configuration-Internal) · [日本語](JA-CSharp-Using-System-Configuration-Internal) · [한국어](KO-CSharp-Using-System-Configuration-Internal)

# `using System.Configuration.Internal;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

System.Configuration が使うホスト連携用コントラクトです。

代表的な型 `IConfigErrorInfo`.

## 使用する場面

従来の構成ホストでエラー情報を扱うインターフェイスを型から見分けます。

## エンジンでの利用可否

- 追加のアセンブリ参照が必要 `using System.Configuration.Internal;`
- アセンブリ `System.Configuration.ConfigurationManager.dll`
- アセンブリが型を別の DLL に転送 `System.Configuration.ConfigurationManager.dll`

## 短い例 · .cs

外部アセンブリを使う例には、配布構成に追加の依存関係が必要です。

```csharp
using System.Configuration.Internal;

System.Console.WriteLine(typeof(IConfigErrorInfo).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using System.Configuration.Internal;

Console.WriteLine(typeof(IConfigErrorInfo).IsInterface);
```

## 関連項目

- [Microsoft Learn · System.Configuration.Internal](https://learn.microsoft.com/dotnet/api/system.configuration.internal?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.internal?view=dotnet-plat-ext-10.0`
