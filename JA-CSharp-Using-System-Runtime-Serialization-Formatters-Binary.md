[Українська](CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [English](EN-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Français](FR-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Español](ES-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-Formatters-Binary)

# `using System.Runtime.Serialization.Formatters.Binary;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

移行作業で参照する、非推奨の BinaryFormatter API を示します。

代表的な型 `BinaryFormatter`.

## 使用する場面

旧形式の移行では `BinaryFormatter` の参照を特定し、明示的なスキーマを持つ対応形式への移行を計画します。

.NET 10 では BinaryFormatter の組み込みシリアル化メソッドが PlatformNotSupportedException をスローします。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Runtime.Serialization.Formatters.Binary;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Runtime.Serialization.Formatters.dll`
- アセンブリが型を別の DLL に転送 `System.Runtime.Serialization.Formatters.dll`

## 短い例 · .cs

```csharp
using System.Runtime.Serialization.Formatters.Binary;

#pragma warning disable SYSLIB0011
System.Console.WriteLine(typeof(BinaryFormatter).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Runtime.Serialization.Formatters.Binary;
using System;

#pragma warning disable SYSLIB0011
Console.WriteLine(typeof(BinaryFormatter).Name);
#pragma warning restore SYSLIB0011
```

## 関連項目

- [Microsoft Learn · BinaryFormatter](https://learn.microsoft.com/dotnet/standard/serialization/binaryformatter-migration-guide)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
