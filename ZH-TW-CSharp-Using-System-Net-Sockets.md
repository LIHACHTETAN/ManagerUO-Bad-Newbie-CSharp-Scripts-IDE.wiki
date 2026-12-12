[Українська](CSharp-Using-System-Net-Sockets) · [Русский](RU-CSharp-Using-System-Net-Sockets) · [English](EN-CSharp-Using-System-Net-Sockets) · [Deutsch](DE-CSharp-Using-System-Net-Sockets) · [Français](FR-CSharp-Using-System-Net-Sockets) · [Italiano](IT-CSharp-Using-System-Net-Sockets) · [Español](ES-CSharp-Using-System-Net-Sockets) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Sockets) · [日本語](JA-CSharp-Using-System-Net-Sockets) · [한국어](KO-CSharp-Using-System-Net-Sockets)

# `using System.Net.Sockets;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

表示傳輸端點與低階通訊端用戶端或伺服器。

代表型別 `Socket`.

## 何時使用

實作需要明確控制位址家族、串流類型與 TCP 輸入輸出的通訊協定時，可使用 `Socket`。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Net.Sockets;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Net.Primitives.dll`, `System.Net.Sockets.dll`
- 組件將型別轉送到另一個 DLL `System.Net.Primitives.dll`, `System.Net.Sockets.dll`

## 簡短範例 · .cs

```csharp
using System.Net.Sockets;

System.Console.WriteLine(typeof(Socket).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Net.Sockets;
using System;

using var socket = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
Console.WriteLine(socket.SocketType);
```

## 相關主題

- [Microsoft Learn · System.Net.Sockets](https://learn.microsoft.com/dotnet/api/system.net.sockets?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
