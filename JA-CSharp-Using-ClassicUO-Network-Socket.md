[Українська](CSharp-Using-ClassicUO-Network-Socket) · [Русский](RU-CSharp-Using-ClassicUO-Network-Socket) · [English](EN-CSharp-Using-ClassicUO-Network-Socket) · [Deutsch](DE-CSharp-Using-ClassicUO-Network-Socket) · [Français](FR-CSharp-Using-ClassicUO-Network-Socket) · [Italiano](IT-CSharp-Using-ClassicUO-Network-Socket) · [Español](ES-CSharp-Using-ClassicUO-Network-Socket) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Network-Socket) · [日本語](JA-CSharp-Using-ClassicUO-Network-Socket) · [한국어](KO-CSharp-Using-ClassicUO-Network-Socket)

# `using ClassicUO.Network.Socket;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

クライアントのソケット層が使用するトランスポートの型です。

代表的な型 `SocketWrapperType`.

## 使用する場面

診断レポートにトランスポート名を一覧表示します。

## エンジンでの利用可否

- 明示的なディレクティブ `using ClassicUO.Network.Socket;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `cuo.dll`

## 短い例 · .cs

```csharp
using ClassicUO.Network.Socket;

System.Console.WriteLine(typeof(SocketWrapperType).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using ClassicUO.Network.Socket;

Console.WriteLine(string.Join(", ", Enum.GetNames<SocketWrapperType>()));
```

## 関連項目

- [UO API](JA-Runtime-API-Alphabetical-Index)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
