[Українська](CSharp-Using-System-Threading-Channels) · [Русский](RU-CSharp-Using-System-Threading-Channels) · [English](EN-CSharp-Using-System-Threading-Channels) · [Deutsch](DE-CSharp-Using-System-Threading-Channels) · [Français](FR-CSharp-Using-System-Threading-Channels) · [Italiano](IT-CSharp-Using-System-Threading-Channels) · [Español](ES-CSharp-Using-System-Threading-Channels) · [繁體中文](ZH-TW-CSharp-Using-System-Threading-Channels) · [日本語](JA-CSharp-Using-System-Threading-Channels) · [한국어](KO-CSharp-Using-System-Threading-Channels)

# `using System.Threading.Channels;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

提供有容量上限或無容量上限的非同步生產者與消費者佇列。

代表型別 `Channel`.

## 何時使用

生產者可能比消費者快，而記憶體中的待處理工作數量需要上限時，可使用 `Channel.CreateBounded`。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Threading.Channels;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Threading.Channels.dll`

## 簡短範例 · .cs

```csharp
using System.Threading.Channels;

System.Console.WriteLine(typeof(Channel).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Threading.Channels;
using System;

var queue = Channel.CreateBounded<int>(2);
await queue.Writer.WriteAsync(42);
queue.Writer.Complete();
Console.WriteLine(await queue.Reader.ReadAsync());
```

## 相關主題

- [Microsoft Learn · System.Threading.Channels](https://learn.microsoft.com/dotnet/api/system.threading.channels?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
