[Українська](CSharp-Using-System-IO-Ports) · [Русский](RU-CSharp-Using-System-IO-Ports) · [English](EN-CSharp-Using-System-IO-Ports) · [Deutsch](DE-CSharp-Using-System-IO-Ports) · [Français](FR-CSharp-Using-System-IO-Ports) · [Italiano](IT-CSharp-Using-System-IO-Ports) · [Español](ES-CSharp-Using-System-IO-Ports) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Ports) · [日本語](JA-CSharp-Using-System-IO-Ports) · [한국어](KO-CSharp-Using-System-IO-Ports)

# `using System.IO.Ports;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

COM ポートに接続されたシリアル機器へのアクセスを構成します。

代表的な型 `SerialPort`.

## 使用する場面

ローカルのシリアル機器を `SerialPort` で設定するときは、ポートを開く前にボーレートやパリティなどを機器の資料に合わせます。

## エンジンでの利用可否

- 追加のアセンブリ参照が必要 `using System.IO.Ports;`
- アセンブリ `System.IO.Ports.dll`
- アセンブリが型を別の DLL に転送 `System.IO.Ports.dll`

## 短い例 · .cs

外部アセンブリを使う例には、配布構成に追加の依存関係が必要です。

```csharp
using System.IO.Ports;

System.Console.WriteLine(typeof(SerialPort).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.IO.Ports;
using System;

using var port = new SerialPort("COM1", 9600);
Console.WriteLine(port.BaudRate);
```

## 関連項目

- [Microsoft Learn · System.IO.Ports](https://learn.microsoft.com/dotnet/api/system.io.ports?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
