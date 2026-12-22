[Українська](CSharp-Events) · [Русский](RU-CSharp-Events) · [English](EN-CSharp-Events) · [Deutsch](DE-CSharp-Events) · [Français](FR-CSharp-Events) · [Italiano](IT-CSharp-Events) · [Español](ES-CSharp-Events) · [繁體中文](ZH-TW-CSharp-Events) · [日本語](JA-CSharp-Events) · [한국어](KO-CSharp-Events)

# 事件和處理程序

[手冊C#](ZH-TW-CSharp-Language-Manual) · [範例UO](ZH-TW-Runtime-API-Alphabetical-Index)

`event` 允許透過 `+=` 對處理程序進行簽名，並透過 `-=` 刪除處理程序。該事件由聲明它的類型引發。外部擁有的處理程序持有訂閱者，因此不再需要訂閱時必須終止訂閱。


[遊戲客戶端事件](ZH-TW-CSharp-Events#uo-client-events)






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var source = new Source();
source.Changed += () => System.Console.WriteLine("Changed");
source.Raise();
class Source { public event System.Action? Changed; public void Raise() => Changed?.Invoke(); }
```

結果:

```text
Changed
```

<!-- SIMPLE-CSharp-END -->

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

<a name="uo-client-events"></a>
## 遊戲客戶端事件

使用 `SubscribeEvent` 訂閱。處理常式會按照下列順序收到引數陣列。

```csharp
IDisposable SubscribeEvent(string name, Action<object?[]> handler);
IDisposable SubscribeEvent(string name, Func<object?[], Task> handler);
```

<a name="uo-journalentry"></a>
### UO.JournalEntry

`string text, int serial, string name, int hue`. 遊戲日誌新增一筆記錄。serial 包含發言者序號的 32 個位元，hue 是文字顏色。

<a name="uo-hitpointschanged"></a>
### UO.HitPointsChanged

`int current, int previous`. 目前角色的生命值已變更。

<a name="uo-manachanged"></a>
### UO.ManaChanged

`int current, int previous`. 目前角色的法力值已變更。

<a name="uo-staminachanged"></a>
### UO.StaminaChanged

`int current, int previous`. 目前角色的耐力已變更。

<a name="uo-connectionchanged"></a>
### UO.ConnectionChanged

`int online`. 角色進入或離開遊戲世界。1 代表在遊戲中，0 代表不在遊戲中。

訂閱接收新事件，初始狀態和過去的日誌不會重播。切換角色後會重新建立屬性基準。離開 `using` 區塊時會取消訂閱。

### 生命值訂閱範例

```csharp
using var subscription = SubscribeEvent("UO.HitPointsChanged", args =>
{
    int current = (int)args[0]!;
    int previous = (int)args[1]!;
    UO.Print($"HP: {previous} -> {current}");
});
await WaitAsync(10_000);
```
