[Українська](CSharp-Using-System-Timers) · [Русский](RU-CSharp-Using-System-Timers) · [English](EN-CSharp-Using-System-Timers) · [Deutsch](DE-CSharp-Using-System-Timers) · [Français](FR-CSharp-Using-System-Timers) · [Italiano](IT-CSharp-Using-System-Timers) · [Español](ES-CSharp-Using-System-Timers) · [繁體中文](ZH-TW-CSharp-Using-System-Timers) · [日本語](JA-CSharp-Using-System-Timers) · [한국어](KO-CSharp-Using-System-Timers)

# `using System.Timers;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

タイマーの間隔が経過したときに 1 回または繰り返しイベントを発生させます。

代表的な型 `Timer`.

## 使用する場面

指定した間隔の後に診断用のコールバックを一度だけ実行するには、`System.Timers.Timer` の `AutoReset = false` を設定します。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Timers;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.ComponentModel.TypeConverter.dll`
- アセンブリが型を別の DLL に転送 `System.ComponentModel.TypeConverter.dll`

## 短い例 · .cs

```csharp
using System.Timers;

System.Console.WriteLine(typeof(Timer).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Timers;
using System;

using var timer = new System.Timers.Timer(250) { AutoReset = false };
Console.WriteLine(timer.Interval);
```

## 関連項目

- [Microsoft Learn · System.Timers](https://learn.microsoft.com/dotnet/api/system.timers?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
