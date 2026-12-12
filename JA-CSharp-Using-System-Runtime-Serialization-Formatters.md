[Українська](CSharp-Using-System-Runtime-Serialization-Formatters) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-Formatters) · [English](EN-CSharp-Using-System-Runtime-Serialization-Formatters) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-Formatters) · [Français](FR-CSharp-Using-System-Runtime-Serialization-Formatters) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-Formatters) · [Español](ES-CSharp-Using-System-Runtime-Serialization-Formatters) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-Formatters) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-Formatters) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-Formatters)

# `using System.Runtime.Serialization.Formatters;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

従来のフォーマッター API との互換性に使われる列挙型を含みます。

代表的な型 `TypeFilterLevel`.

## 使用する場面

レガシーデータを移行するときは `TypeFilterLevel` を従来のフォーマッター設定として読み解きます。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Runtime.Serialization.Formatters;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Runtime.Serialization.Formatters.dll`
- アセンブリが型を別の DLL に転送 `System.Runtime.Serialization.Formatters.dll`

## 短い例 · .cs

```csharp
using System.Runtime.Serialization.Formatters;

System.Console.WriteLine(typeof(TypeFilterLevel).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Runtime.Serialization.Formatters;
using System;

Console.WriteLine(typeof(TypeFilterLevel).Name);
```

## 関連項目

- [Microsoft Learn · System.Runtime.Serialization.Formatters](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.formatters?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
