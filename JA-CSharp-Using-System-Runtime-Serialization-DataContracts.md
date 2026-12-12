[Українська](CSharp-Using-System-Runtime-Serialization-DataContracts) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-DataContracts) · [English](EN-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Français](FR-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Español](ES-CSharp-Using-System-Runtime-Serialization-DataContracts) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-DataContracts) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-DataContracts) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-DataContracts)

# `using System.Runtime.Serialization.DataContracts;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

データ契約のメタデータを扱う基盤を含みます。

代表的な型 `DataContract`.

## 使用する場面

シリアライザーの実装や契約表現とのアセンブリ互換性を調べる際は `DataContract` 型を確認します。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Runtime.Serialization.DataContracts;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Private.DataContractSerialization.dll`
- アセンブリが型を別の DLL に転送 `System.Private.DataContractSerialization.dll`

## 短い例 · .cs

```csharp
using System.Runtime.Serialization.DataContracts;

System.Console.WriteLine(typeof(DataContract).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Runtime.Serialization.DataContracts;
using System;

Console.WriteLine(typeof(DataContract).FullName);
```

## 関連項目

- [Microsoft Learn · System.Runtime.Serialization.DataContracts](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.datacontracts?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
