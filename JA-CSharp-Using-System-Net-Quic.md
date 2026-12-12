[Українська](CSharp-Using-System-Net-Quic) · [Русский](RU-CSharp-Using-System-Net-Quic) · [English](EN-CSharp-Using-System-Net-Quic) · [Deutsch](DE-CSharp-Using-System-Net-Quic) · [Français](FR-CSharp-Using-System-Net-Quic) · [Italiano](IT-CSharp-Using-System-Net-Quic) · [Español](ES-CSharp-Using-System-Net-Quic) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Quic) · [日本語](JA-CSharp-Using-System-Net-Quic) · [한국어](KO-CSharp-Using-System-Net-Quic)

# `using System.Net.Quic;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

QUIC 接続と多重化されたストリームを表します。

代表的な型 `QuicConnection`.

## 使用する場面

QUIC を選ぶ前に `QuicConnection.IsSupported` を確認し、現在のプラットフォームが非対応なら別のトランスポートを使います。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Net.Quic;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Net.Quic.dll`

## 短い例 · .cs

```csharp
using System.Net.Quic;

System.Console.WriteLine(typeof(QuicConnection).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Net.Quic;
using System;

Console.WriteLine(QuicConnection.IsSupported);
```

## 関連項目

- [Microsoft Learn · System.Net.Quic](https://learn.microsoft.com/dotnet/api/system.net.quic?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
