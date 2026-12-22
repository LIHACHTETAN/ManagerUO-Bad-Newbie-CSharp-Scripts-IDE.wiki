[Українська](CSharp-Events) · [Русский](RU-CSharp-Events) · [English](EN-CSharp-Events) · [Deutsch](DE-CSharp-Events) · [Français](FR-CSharp-Events) · [Italiano](IT-CSharp-Events) · [Español](ES-CSharp-Events) · [繁體中文](ZH-TW-CSharp-Events) · [日本語](JA-CSharp-Events) · [한국어](KO-CSharp-Events)

# イベントとハンドラー

[マニュアルC#](JA-CSharp-Language-Manual) · [例題UO](JA-Runtime-API-Alphabetical-Index)

`event` を使用すると、`+=` を介してハンドラーに署名し、`-=` を介して削除できます。イベントは、それを宣言した型によって発生します。外部所有のハンドラーがサブスクライバーを保持するため、サブスクリプションが不要になった場合はサブスクリプションを終了する必要があります。


[ゲームクライアントのイベント](JA-CSharp-Events#uo-client-events)






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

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

これらの例は、独自の C# クラスのイベントを説明します。ゲームイベントはAPI ホストによって別途提供されます。それらの名前、引数、ライフサイクルは、特定のイベントのドキュメントと一致する必要があります。

公式ドキュメント: [イベントとハンドラー - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/events/)。

<a name="uo-client-events"></a>
## ゲームクライアントのイベント

`SubscribeEvent` で購読します。ハンドラーは次の順序で引数の配列を受け取ります。

```csharp
IDisposable SubscribeEvent(string name, Action<object?[]> handler);
IDisposable SubscribeEvent(string name, Func<object?[], Task> handler);
```

<a name="uo-journalentry"></a>
### UO.JournalEntry

`string text, int serial, string name, int hue`. 新しいジャーナル項目です。serial は発言者のシリアルの32ビットを、hue は文字色を表します。

<a name="uo-hitpointschanged"></a>
### UO.HitPointsChanged

`int current, int previous`. 現在のキャラクターのHPが変化しました。

<a name="uo-manachanged"></a>
### UO.ManaChanged

`int current, int previous`. 現在のキャラクターのマナが変化しました。

<a name="uo-staminachanged"></a>
### UO.StaminaChanged

`int current, int previous`. 現在のキャラクターのスタミナが変化しました。

<a name="uo-connectionchanged"></a>
### UO.ConnectionChanged

`int online`. キャラクターがゲーム世界に入り、または離れました。1 はゲーム内、0 はゲーム外を表します。

購読は新しいイベントを受け取ります。初期状態や以前のジャーナル項目は再送されません。キャラクター切り替え時には基準値が更新されます。`using` ブロックを抜けると購読は解除されます。

### HPイベントの購読例

```csharp
using var subscription = SubscribeEvent("UO.HitPointsChanged", args =>
{
    int current = (int)args[0]!;
    int previous = (int)args[1]!;
    UO.Print($"HP: {previous} -> {current}");
});
await WaitAsync(10_000);
```
