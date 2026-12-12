[Українська](CSharp-Using-System-Runtime-Serialization-Json) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-Json) · [English](EN-CSharp-Using-System-Runtime-Serialization-Json) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-Json) · [Français](FR-CSharp-Using-System-Runtime-Serialization-Json) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-Json) · [Español](ES-CSharp-Using-System-Runtime-Serialization-Json) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-Json) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-Json) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-Json)

# `using System.Runtime.Serialization.Json;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

データ契約を使用するコードで JSON を読み書きします。

代表的な型 `DataContractJsonSerializer`.

## 使用する場面

既存クライアントとの間で従来の JSON データ契約表現を維持するには `DataContractJsonSerializer` を使います。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Runtime.Serialization.Json;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Private.DataContractSerialization.dll`
- アセンブリが型を別の DLL に転送 `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Json.dll`

## 短い例 · .cs

```csharp
using System.Runtime.Serialization.Json;

System.Console.WriteLine(typeof(DataContractJsonSerializer).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Runtime.Serialization.Json;
using System;

using var data = new System.IO.MemoryStream();
var serializer = new DataContractJsonSerializer(typeof(int));
serializer.WriteObject(data, 42);
Console.WriteLine(System.Text.Encoding.UTF8.GetString(data.ToArray()));
```

## 関連項目

- [Microsoft Learn · System.Runtime.Serialization.Json](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.json?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
