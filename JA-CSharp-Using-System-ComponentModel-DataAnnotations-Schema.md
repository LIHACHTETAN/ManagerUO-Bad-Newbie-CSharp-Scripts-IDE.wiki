[Українська](CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [Русский](RU-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [English](EN-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [Deutsch](DE-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [Français](FR-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [Italiano](IT-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [Español](ES-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [繁體中文](ZH-TW-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [日本語](JA-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [한국어](KO-CSharp-Using-System-ComponentModel-DataAnnotations-Schema)

# `using System.ComponentModel.DataAnnotations.Schema;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

モデルのメンバーとデータベースのスキーマ名や列名を対応付けるメタデータです。

代表的な型 `ColumnAttribute`.

## 使用する場面

対応するリレーショナルマッパーで既存の列名を指定します。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.ComponentModel.DataAnnotations.Schema;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.ComponentModel.Annotations.dll`
- アセンブリが型を別の DLL に転送 `System.ComponentModel.Annotations.dll`

## 短い例 · .cs

```csharp
using System.ComponentModel.DataAnnotations.Schema;

System.Console.WriteLine(typeof(ColumnAttribute).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using System.ComponentModel.DataAnnotations.Schema;

var mapping = new ColumnAttribute("quantity");
Console.WriteLine(mapping.Name);
```

## 関連項目

- [Microsoft Learn · System.ComponentModel.DataAnnotations.Schema](https://learn.microsoft.com/dotnet/api/system.componentmodel.dataannotations.schema?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.schema?view=net-10.0`
