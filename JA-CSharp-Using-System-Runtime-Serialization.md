[Українська](CSharp-Using-System-Runtime-Serialization) · [Русский](RU-CSharp-Using-System-Runtime-Serialization) · [English](EN-CSharp-Using-System-Runtime-Serialization) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization) · [Français](FR-CSharp-Using-System-Runtime-Serialization) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization) · [Español](ES-CSharp-Using-System-Runtime-Serialization) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization) · [日本語](JA-CSharp-Using-System-Runtime-Serialization) · [한국어](KO-CSharp-Using-System-Runtime-Serialization)

# `using System.Runtime.Serialization;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

明示的なデータ契約でオブジェクトをシリアル化し、カスタムリゾルバーに対応します。

代表的な型 `DataContractSerializer`.

## 使用する場面

XML データ契約を既に共有するコンポーネント間で型付きの値を往復させるには `DataContractSerializer` を使います。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Runtime.Serialization;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Private.CoreLib.dll`, `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Formatters.dll`, `System.Runtime.Serialization.Primitives.dll`
- アセンブリが型を別の DLL に転送 `System.Private.CoreLib.dll`, `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Formatters.dll`, `System.Runtime.Serialization.Json.dll`, `System.Runtime.Serialization.Primitives.dll`, `System.Runtime.Serialization.Schema.dll`, `System.Runtime.Serialization.Xml.dll`, `System.Runtime.dll`

## 短い例 · .cs

```csharp
using System.Runtime.Serialization;

System.Console.WriteLine(typeof(DataContractSerializer).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Runtime.Serialization;
using System;

using var data = new System.IO.MemoryStream();
var serializer = new DataContractSerializer(typeof(int));
serializer.WriteObject(data, 42);
data.Position = 0;
Console.WriteLine(serializer.ReadObject(data));
```

## 関連項目

- [Microsoft Learn · System.Runtime.Serialization](https://learn.microsoft.com/dotnet/api/system.runtime.serialization?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
