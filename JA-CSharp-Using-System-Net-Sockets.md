[Українська](CSharp-Using-System-Net-Sockets) · [Русский](RU-CSharp-Using-System-Net-Sockets) · [English](EN-CSharp-Using-System-Net-Sockets) · [Deutsch](DE-CSharp-Using-System-Net-Sockets) · [Français](FR-CSharp-Using-System-Net-Sockets) · [Italiano](IT-CSharp-Using-System-Net-Sockets) · [Español](ES-CSharp-Using-System-Net-Sockets) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Sockets) · [日本語](JA-CSharp-Using-System-Net-Sockets) · [한국어](KO-CSharp-Using-System-Net-Sockets)

# `using System.Net.Sockets;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

トランスポートエンドポイントと低レベルのソケットクライアントやサーバーを表します。

代表的な型 `Socket`.

## 使用する場面

アドレスファミリ、ストリームの種類、TCP 入出力を明示的に制御するプロトコルには `Socket` を使います。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Net.Sockets;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Net.Primitives.dll`, `System.Net.Sockets.dll`
- アセンブリが型を別の DLL に転送 `System.Net.Primitives.dll`, `System.Net.Sockets.dll`

## 短い例 · .cs

```csharp
using System.Net.Sockets;

System.Console.WriteLine(typeof(Socket).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Net.Sockets;
using System;

using var socket = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
Console.WriteLine(socket.SocketType);
```

## 関連項目

- [Microsoft Learn · System.Net.Sockets](https://learn.microsoft.com/dotnet/api/system.net.sockets?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
