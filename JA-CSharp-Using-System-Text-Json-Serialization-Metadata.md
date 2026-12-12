[Українська](CSharp-Using-System-Text-Json-Serialization-Metadata) · [Русский](RU-CSharp-Using-System-Text-Json-Serialization-Metadata) · [English](EN-CSharp-Using-System-Text-Json-Serialization-Metadata) · [Deutsch](DE-CSharp-Using-System-Text-Json-Serialization-Metadata) · [Français](FR-CSharp-Using-System-Text-Json-Serialization-Metadata) · [Italiano](IT-CSharp-Using-System-Text-Json-Serialization-Metadata) · [Español](ES-CSharp-Using-System-Text-Json-Serialization-Metadata) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Json-Serialization-Metadata) · [日本語](JA-CSharp-Using-System-Text-Json-Serialization-Metadata) · [한국어](KO-CSharp-Using-System-Text-Json-Serialization-Metadata)

# `using System.Text.Json.Serialization.Metadata;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

JSON シリアライザーがリフレクションで取得する契約をカスタマイズします。

代表的な型 `DefaultJsonTypeInfoResolver`.

## 使用する場面

診断や調整で `JsonSerializer` が参照する型契約を調べるには `DefaultJsonTypeInfoResolver` を使います。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Text.Json.Serialization.Metadata;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Text.Json.dll`

## 短い例 · .cs

```csharp
using System.Text.Json.Serialization.Metadata;

System.Console.WriteLine(typeof(DefaultJsonTypeInfoResolver).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Text.Json.Serialization.Metadata;
using System;

var resolver = new DefaultJsonTypeInfoResolver();
var options = new System.Text.Json.JsonSerializerOptions { TypeInfoResolver = resolver };
Console.WriteLine(options.GetTypeInfo(typeof(int)).Type.Name);
```

## 関連項目

- [Microsoft Learn · System.Text.Json.Serialization.Metadata](https://learn.microsoft.com/dotnet/api/system.text.json.serialization.metadata?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
