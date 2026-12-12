[Українська](CSharp-Using-System-Threading-Channels) · [Русский](RU-CSharp-Using-System-Threading-Channels) · [English](EN-CSharp-Using-System-Threading-Channels) · [Deutsch](DE-CSharp-Using-System-Threading-Channels) · [Français](FR-CSharp-Using-System-Threading-Channels) · [Italiano](IT-CSharp-Using-System-Threading-Channels) · [Español](ES-CSharp-Using-System-Threading-Channels) · [繁體中文](ZH-TW-CSharp-Using-System-Threading-Channels) · [日本語](JA-CSharp-Using-System-Threading-Channels) · [한국어](KO-CSharp-Using-System-Threading-Channels)

# `using System.Threading.Channels;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

容量に上限がある場合とない場合に使える非同期のプロデューサー・コンシューマーキューを提供します。

代表的な型 `Channel`.

## 使用する場面

生成側が処理側より速く、メモリ上の保留項目数を制限する必要がある場合は `Channel.CreateBounded` を使います。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Threading.Channels;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Threading.Channels.dll`

## 短い例 · .cs

```csharp
using System.Threading.Channels;

System.Console.WriteLine(typeof(Channel).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Threading.Channels;
using System;

var queue = Channel.CreateBounded<int>(2);
await queue.Writer.WriteAsync(42);
queue.Writer.Complete();
Console.WriteLine(await queue.Reader.ReadAsync());
```

## 関連項目

- [Microsoft Learn · System.Threading.Channels](https://learn.microsoft.com/dotnet/api/system.threading.channels?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
