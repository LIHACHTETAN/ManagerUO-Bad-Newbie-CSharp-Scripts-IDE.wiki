[Українська](CSharp-Using-System-Text-Json) · [Русский](RU-CSharp-Using-System-Text-Json) · [English](EN-CSharp-Using-System-Text-Json) · [Deutsch](DE-CSharp-Using-System-Text-Json) · [Français](FR-CSharp-Using-System-Text-Json) · [Italiano](IT-CSharp-Using-System-Text-Json) · [Español](ES-CSharp-Using-System-Text-Json) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Json) · [日本語](JA-CSharp-Using-System-Text-Json) · [한국어](KO-CSharp-Using-System-Text-Json)

# `using System.Text.Json;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

構造化された JSON を読み取り、通常の .NET オブジェクトをシリアル化します。

代表的な型 `JsonDocument`.

## 使用する場面

JSON の特定のプロパティだけを読む場合は `JsonDocument` を使い、読み取り後に破棄します。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Text.Json;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Text.Json.dll`

## 短い例 · .cs

```csharp
using System.Text.Json;

System.Console.WriteLine(typeof(JsonDocument).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Text.Json;
using System;

using var json = JsonDocument.Parse("""{"count":3}""");
Console.WriteLine(json.RootElement.GetProperty("count").GetInt32());
```

## 関連項目

- [Microsoft Learn · System.Text.Json](https://learn.microsoft.com/dotnet/api/system.text.json?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
