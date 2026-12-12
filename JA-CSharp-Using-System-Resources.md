[Українська](CSharp-Using-System-Resources) · [Русский](RU-CSharp-Using-System-Resources) · [English](EN-CSharp-Using-System-Resources) · [Deutsch](DE-CSharp-Using-System-Resources) · [Français](FR-CSharp-Using-System-Resources) · [Italiano](IT-CSharp-Using-System-Resources) · [Español](ES-CSharp-Using-System-Resources) · [繁體中文](ZH-TW-CSharp-Using-System-Resources) · [日本語](JA-CSharp-Using-System-Resources) · [한국어](KO-CSharp-Using-System-Resources)

# `using System.Resources;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

ローカライズ済みのコンパイル済みリソースを読み取り、書き込み、選択します。

代表的な型 `ResourceWriter`.

## 使用する場面

画面表示の文字列などのキーと値からバイナリ `.resources` を作るには `ResourceWriter` を使います。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Resources;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Private.CoreLib.dll`, `System.Resources.Writer.dll`
- アセンブリが型を別の DLL に転送 `System.Private.CoreLib.dll`, `System.Resources.Writer.dll`, `System.Runtime.dll`

## 短い例 · .cs

```csharp
using System.Resources;

System.Console.WriteLine(typeof(ResourceWriter).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Resources;
using System;

using var data = new System.IO.MemoryStream();
using var writer = new ResourceWriter(data);
writer.AddResource("Message", "Ready");
writer.Generate();
Console.WriteLine(data.Length > 0);
```

## 関連項目

- [Microsoft Learn · System.Resources](https://learn.microsoft.com/dotnet/api/system.resources?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
