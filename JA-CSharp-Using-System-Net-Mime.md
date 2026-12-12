[Українська](CSharp-Using-System-Net-Mime) · [Русский](RU-CSharp-Using-System-Net-Mime) · [English](EN-CSharp-Using-System-Net-Mime) · [Deutsch](DE-CSharp-Using-System-Net-Mime) · [Français](FR-CSharp-Using-System-Net-Mime) · [Italiano](IT-CSharp-Using-System-Net-Mime) · [Español](ES-CSharp-Using-System-Net-Mime) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Mime) · [日本語](JA-CSharp-Using-System-Net-Mime) · [한국어](KO-CSharp-Using-System-Net-Mime)

# `using System.Net.Mime;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

MIME コンテンツの種類、添付ファイルの配置、転送エンコーディングを記述します。

代表的な型 `ContentType`.

## 使用する場面

テキスト添付の MIME 宣言を `ContentType` で解析し、`charset` の値を別に保持します。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Net.Mime;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Net.Mail.dll`
- アセンブリが型を別の DLL に転送 `System.Net.Mail.dll`

## 短い例 · .cs

```csharp
using System.Net.Mime;

System.Console.WriteLine(typeof(ContentType).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Net.Mime;
using System;

var mime = new ContentType("text/plain; charset=utf-8");
Console.WriteLine(mime.MediaType);
```

## 関連項目

- [Microsoft Learn · System.Net.Mime](https://learn.microsoft.com/dotnet/api/system.net.mime?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
