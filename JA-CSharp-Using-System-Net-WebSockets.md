[Українська](CSharp-Using-System-Net-WebSockets) · [Русский](RU-CSharp-Using-System-Net-WebSockets) · [English](EN-CSharp-Using-System-Net-WebSockets) · [Deutsch](DE-CSharp-Using-System-Net-WebSockets) · [Français](FR-CSharp-Using-System-Net-WebSockets) · [Italiano](IT-CSharp-Using-System-Net-WebSockets) · [Español](ES-CSharp-Using-System-Net-WebSockets) · [繁體中文](ZH-TW-CSharp-Using-System-Net-WebSockets) · [日本語](JA-CSharp-Using-System-Net-WebSockets) · [한국어](KO-CSharp-Using-System-Net-WebSockets)

# `using System.Net.WebSockets;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

WebSocket のセッション、フレーム、終了時の状態を定義します。

代表的な型 `ClientWebSocket`.

## 使用する場面

リアルタイム更新クライアントでは `ClientWebSocket.State` を確認し、双方向接続を読み取るか閉じるかを判断します。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Net.WebSockets;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Net.HttpListener.dll`, `System.Net.WebSockets.Client.dll`, `System.Net.WebSockets.dll`
- アセンブリが型を別の DLL に転送 `System.Net.HttpListener.dll`, `System.Net.WebSockets.Client.dll`, `System.Net.WebSockets.dll`

## 短い例 · .cs

```csharp
using System.Net.WebSockets;

System.Console.WriteLine(typeof(ClientWebSocket).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Net.WebSockets;
using System;

using var socket = new ClientWebSocket();
Console.WriteLine(socket.State);
```

## 関連項目

- [Microsoft Learn · System.Net.WebSockets](https://learn.microsoft.com/dotnet/api/system.net.websockets?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
