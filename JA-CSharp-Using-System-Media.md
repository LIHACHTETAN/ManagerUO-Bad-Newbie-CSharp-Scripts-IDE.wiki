[Українська](CSharp-Using-System-Media) · [Русский](RU-CSharp-Using-System-Media) · [English](EN-CSharp-Using-System-Media) · [Deutsch](DE-CSharp-Using-System-Media) · [Français](FR-CSharp-Using-System-Media) · [Italiano](IT-CSharp-Using-System-Media) · [Español](ES-CSharp-Using-System-Media) · [繁體中文](ZH-TW-CSharp-Using-System-Media) · [日本語](JA-CSharp-Using-System-Media) · [한국어](KO-CSharp-Using-System-Media)

# `using System.Media;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

WAV 音声と Windows のシステムサウンドを再生します。

代表的な型 `SoundPlayer`.

## 使用する場面

アプリケーションが必要な時点で鳴らす短い Windows の WAV 通知音には、`SoundPlayer.SoundLocation` を設定します。

## エンジンでの利用可否

- 追加のアセンブリ参照が必要 `using System.Media;`
- アセンブリ `System.Windows.Extensions.dll`
- アセンブリが型を別の DLL に転送 `System.Windows.Extensions.dll`

## 短い例 · .cs

外部アセンブリを使う例には、配布構成に追加の依存関係が必要です。

```csharp
using System.Media;

System.Console.WriteLine(typeof(SoundPlayer).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Media;
using System;

using var player = new SoundPlayer("notice.wav");
Console.WriteLine(player.SoundLocation);
```

## 関連項目

- [Microsoft Learn · System.Media](https://learn.microsoft.com/dotnet/api/system.media?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
