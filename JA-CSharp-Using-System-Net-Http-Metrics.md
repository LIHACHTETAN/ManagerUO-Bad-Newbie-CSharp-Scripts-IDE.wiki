[Українська](CSharp-Using-System-Net-Http-Metrics) · [Русский](RU-CSharp-Using-System-Net-Http-Metrics) · [English](EN-CSharp-Using-System-Net-Http-Metrics) · [Deutsch](DE-CSharp-Using-System-Net-Http-Metrics) · [Français](FR-CSharp-Using-System-Net-Http-Metrics) · [Italiano](IT-CSharp-Using-System-Net-Http-Metrics) · [Español](ES-CSharp-Using-System-Net-Http-Metrics) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Http-Metrics) · [日本語](JA-CSharp-Using-System-Net-Http-Metrics) · [한국어](KO-CSharp-Using-System-Net-Http-Metrics)

# `using System.Net.Http.Metrics;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

HTTP クライアントのメトリックにコンテキストタグを付けます。

代表的な型 `HttpMetricsEnrichmentContext`.

## 使用する場面

HTTP のメトリックに機能名など種類の少ないラベルを付けるには `HttpMetricsEnrichmentContext` を使います。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Net.Http.Metrics;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Net.Http.dll`

## 短い例 · .cs

```csharp
using System.Net.Http.Metrics;

System.Console.WriteLine(typeof(HttpMetricsEnrichmentContext).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Net.Http.Metrics;
using System;

using var request = new System.Net.Http.HttpRequestMessage();
HttpMetricsEnrichmentContext.AddCallback(request, context => context.AddCustomTag("feature", "example"));
Console.WriteLine("metric callback registered");
```

## 関連項目

- [Microsoft Learn · System.Net.Http.Metrics](https://learn.microsoft.com/dotnet/api/system.net.http.metrics?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
