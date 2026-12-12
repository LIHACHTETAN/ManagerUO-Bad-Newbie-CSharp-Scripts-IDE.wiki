[Українська](CSharp-Using-System-Net-Http) · [Русский](RU-CSharp-Using-System-Net-Http) · [English](EN-CSharp-Using-System-Net-Http) · [Deutsch](DE-CSharp-Using-System-Net-Http) · [Français](FR-CSharp-Using-System-Net-Http) · [Italiano](IT-CSharp-Using-System-Net-Http) · [Español](ES-CSharp-Using-System-Net-Http) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Http) · [日本語](JA-CSharp-Using-System-Net-Http) · [한국어](KO-CSharp-Using-System-Net-Http)

# `using System.Net.Http;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

HTTP 要求を組み立て、キャンセルとストリーミングに対応した方法で応答を読み取ります。

代表的な型 `HttpClient`.

## 使用する場面

再利用する `HttpClient` で送信する前に、`HttpRequestMessage` でメソッド、URL、ヘッダーを指定します。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Net.Http;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Net.Http.dll`
- アセンブリが型を別の DLL に転送 `System.Net.Http.dll`

## 短い例 · .cs

```csharp
using System.Net.Http;

System.Console.WriteLine(typeof(HttpClient).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Net.Http;
using System;

using var request = new HttpRequestMessage(HttpMethod.Get, "https://example.invalid/status");
Console.WriteLine(request.Method);
```

## 関連項目

- [Microsoft Learn · System.Net.Http](https://learn.microsoft.com/dotnet/api/system.net.http?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
