[Українська](CSharp-Using-System-Threading-Tasks-Dataflow) · [Русский](RU-CSharp-Using-System-Threading-Tasks-Dataflow) · [English](EN-CSharp-Using-System-Threading-Tasks-Dataflow) · [Deutsch](DE-CSharp-Using-System-Threading-Tasks-Dataflow) · [Français](FR-CSharp-Using-System-Threading-Tasks-Dataflow) · [Italiano](IT-CSharp-Using-System-Threading-Tasks-Dataflow) · [Español](ES-CSharp-Using-System-Threading-Tasks-Dataflow) · [繁體中文](ZH-TW-CSharp-Using-System-Threading-Tasks-Dataflow) · [日本語](JA-CSharp-Using-System-Threading-Tasks-Dataflow) · [한국어](KO-CSharp-Using-System-Threading-Tasks-Dataflow)

# `using System.Threading.Tasks.Dataflow;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

以可設定的區塊連接非同步處理階段。

代表型別 `BufferBlock<int>`.

## 何時使用

非同步處理階段之間需要暫存等待的中間訊息時，可使用 `BufferBlock<T>`。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Threading.Tasks.Dataflow;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Threading.Tasks.Dataflow.dll`

## 簡短範例 · .cs

```csharp
using System.Threading.Tasks.Dataflow;

System.Console.WriteLine(typeof(BufferBlock<int>).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Threading.Tasks.Dataflow;
using System;

var buffer = new BufferBlock<int>();
buffer.Post(42);
Console.WriteLine(await buffer.ReceiveAsync());
buffer.Complete();
```

## 相關主題

- [Microsoft Learn · System.Threading.Tasks.Dataflow](https://learn.microsoft.com/dotnet/api/system.threading.tasks.dataflow?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
