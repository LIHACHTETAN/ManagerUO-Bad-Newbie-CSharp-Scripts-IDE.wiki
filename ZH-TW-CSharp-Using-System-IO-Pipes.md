[Українська](CSharp-Using-System-IO-Pipes) · [Русский](RU-CSharp-Using-System-IO-Pipes) · [English](EN-CSharp-Using-System-IO-Pipes) · [Deutsch](DE-CSharp-Using-System-IO-Pipes) · [Français](FR-CSharp-Using-System-IO-Pipes) · [Italiano](IT-CSharp-Using-System-IO-Pipes) · [Español](ES-CSharp-Using-System-IO-Pipes) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Pipes) · [日本語](JA-CSharp-Using-System-IO-Pipes) · [한국어](KO-CSharp-Using-System-IO-Pipes)

# `using System.IO.Pipes;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

提供用於本機處理程序間通訊的匿名管線與具名管線。

代表型別 `NamedPipeClientStream`.

## 何時使用

用戶端處理程序透過約定的管線名稱連線至本機服務時，可使用 `NamedPipeClientStream`。

## 引擎中的可用性

- 明確匯入指示詞 `using System.IO.Pipes;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.IO.Pipes.dll`
- 組件將型別轉送到另一個 DLL `System.IO.Pipes.AccessControl.dll`, `System.IO.Pipes.dll`

## 簡短範例 · .cs

```csharp
using System.IO.Pipes;

System.Console.WriteLine(typeof(NamedPipeClientStream).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.IO.Pipes;
using System;

using var connection = new NamedPipeClientStream(".", "example-pipe");
Console.WriteLine(connection.IsConnected);
```

## 相關主題

- [Microsoft Learn · System.IO.Pipes](https://learn.microsoft.com/dotnet/api/system.io.pipes?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
