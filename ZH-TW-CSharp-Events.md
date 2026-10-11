[Українська](CSharp-Events) · [Русский](RU-CSharp-Events) · [English](EN-CSharp-Events) · [Deutsch](DE-CSharp-Events) · [Français](FR-CSharp-Events) · [Italiano](IT-CSharp-Events) · [Español](ES-CSharp-Events) · [繁體中文](ZH-TW-CSharp-Events) · [日本語](JA-CSharp-Events) · [한국어](KO-CSharp-Events)

# 事件和處理程序

[手冊C#](ZH-TW-CSharp-Language-Manual) · [範例UO](ZH-TW-Runtime-API-Alphabetical-Index)

`event` 允許透過 `+=` 對處理程序進行簽名，並透過 `-=` 刪除處理程序。該事件由聲明它的類型引發。外部擁有的處理程序持有訂閱者，因此不再需要訂閱時必須終止訂閱。

```csharp
sealed class Progress
{
    public event Action<int>? Changed;
    public void Report(int value) => Changed?.Invoke(value);
}

var progress = new Progress();
Action<int> handler = value => UO.Print($"Progress={value}");
progress.Changed += handler;
progress.Report(1);
progress.Changed -= handler;
```

```csharp
sealed class Signal
{
    public event EventHandler? Ready;
    public void Raise() => Ready?.Invoke(this, EventArgs.Empty);
}

var signal = new Signal();
signal.Ready += (_, _) => UO.Print("Ready");
signal.Raise();
```

這些範例描述了它們自己的 C# 類別的事件。遊戲賽事由API主辦單位單獨提供；它們的名稱、參數和生命週期必須與特定事件文件相符。

官方文件：[事件和處理程序 - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/events/)。
