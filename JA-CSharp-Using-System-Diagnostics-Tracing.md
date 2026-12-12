[Українська](CSharp-Using-System-Diagnostics-Tracing) · [Русский](RU-CSharp-Using-System-Diagnostics-Tracing) · [English](EN-CSharp-Using-System-Diagnostics-Tracing) · [Deutsch](DE-CSharp-Using-System-Diagnostics-Tracing) · [Français](FR-CSharp-Using-System-Diagnostics-Tracing) · [Italiano](IT-CSharp-Using-System-Diagnostics-Tracing) · [Español](ES-CSharp-Using-System-Diagnostics-Tracing) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-Tracing) · [日本語](JA-CSharp-Using-System-Diagnostics-Tracing) · [한국어](KO-CSharp-Using-System-Diagnostics-Tracing)

# `using System.Diagnostics.Tracing;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

構造化イベントの発行、リスナー、ペイロードの型です。

代表的な型 `EventSource`.

## 使用する場面

リスナーが有効なときに名前付きイベントを発行し、ローカル診断に使います。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Diagnostics.Tracing;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Private.CoreLib.dll`
- アセンブリが型を別の DLL に転送 `System.Diagnostics.Tracing.dll`, `System.Private.CoreLib.dll`

## 短い例 · .cs

```csharp
using System.Diagnostics.Tracing;

System.Console.WriteLine(typeof(EventSource).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using System.Diagnostics.Tracing;

using var trace = new EventSource("Example-Inventory");
if (trace.IsEnabled()) trace.Write("Refresh", new { Count = 42 });
Console.WriteLine(trace.Name);
```

## 関連項目

- [Microsoft Learn · System.Diagnostics.Tracing](https://learn.microsoft.com/dotnet/api/system.diagnostics.tracing?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.tracing?view=net-10.0`
