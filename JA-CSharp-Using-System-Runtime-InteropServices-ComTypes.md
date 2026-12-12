[Українська](CSharp-Using-System-Runtime-InteropServices-ComTypes) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [English](EN-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-ComTypes)

# `using System.Runtime.InteropServices.ComTypes;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

Windows との相互運用に必要な COM インターフェイスとレイアウトを表します。

代表的な型 `STATSTG`.

## 使用する場面

Windows COM の `IStream.Stat` が返したストリームのサイズは `STATSTG.cbSize` で読み取ります。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Runtime.InteropServices.ComTypes;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- アセンブリが型を別の DLL に転送 `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`

## 短い例 · .cs

```csharp
using System.Runtime.InteropServices.ComTypes;

System.Console.WriteLine(typeof(STATSTG).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Runtime.InteropServices.ComTypes;
using System;

var storage = new STATSTG { cbSize = 128 };
Console.WriteLine(storage.cbSize);
```

## 関連項目

- [Microsoft Learn · System.Runtime.InteropServices.ComTypes](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.comtypes?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
