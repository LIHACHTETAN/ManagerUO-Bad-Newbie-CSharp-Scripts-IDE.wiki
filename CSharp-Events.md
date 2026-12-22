[Українська](CSharp-Events) · [Русский](RU-CSharp-Events) · [English](EN-CSharp-Events) · [Deutsch](DE-CSharp-Events) · [Français](FR-CSharp-Events) · [Italiano](IT-CSharp-Events) · [Español](ES-CSharp-Events) · [繁體中文](ZH-TW-CSharp-Events) · [日本語](JA-CSharp-Events) · [한국어](KO-CSharp-Events)

# Події та обробники

[Посібник C#](CSharp-Language-Manual) · [Приклади UO](Runtime-API-Alphabetical-Index)

`event` дозволяє підписувати обробники через `+=` та видаляти через `-=`. Виклик події виконує тип, що оголосив його. Обробник із зовнішнім власником утримує передплатника, тому підписку потрібно завершувати, коли вона більше не потрібна.


[Події ігрового клієнта](CSharp-Events#uo-client-events)






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var source = new Source();
source.Changed += () => System.Console.WriteLine("Changed");
source.Raise();
class Source { public event System.Action? Changed; public void Raise() => Changed?.Invoke(); }
```

Результат:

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

Ці приклади описують події власних C#-класів. Ігрові події надаються окремо API хоста; їхні імена, аргументи та життєвий цикл мають відповідати документації конкретної події.

Офіційна документація: [Події та обробники – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/events/).

<a name="uo-client-events"></a>
## Події ігрового клієнта

Підпишіться через `SubscribeEvent`. Обробник отримує масив аргументів у наведеному порядку.

```csharp
IDisposable SubscribeEvent(string name, Action<object?[]> handler);
IDisposable SubscribeEvent(string name, Func<object?[], Task> handler);
```

<a name="uo-journalentry"></a>
### UO.JournalEntry

`string text, int serial, string name, int hue`. Новий запис ігрового журналу. serial передає 32 біти серійного номера, hue — колір.

<a name="uo-hitpointschanged"></a>
### UO.HitPointsChanged

`int current, int previous`. Зміна очок здоров’я поточного персонажа.

<a name="uo-manachanged"></a>
### UO.ManaChanged

`int current, int previous`. Зміна мани поточного персонажа.

<a name="uo-staminachanged"></a>
### UO.StaminaChanged

`int current, int previous`. Зміна витривалості поточного персонажа.

<a name="uo-connectionchanged"></a>
### UO.ConnectionChanged

`int online`. Зміна стану входу у світ. 1 — у грі, 0 — поза грою.

Початкові значення та попередні записи не відтворюються. Після зміни персонажа його показники стають новою початковою точкою. `using` скасовує підписку під час виходу з блоку.

### Приклад підписки на зміну здоров’я

```csharp
using var subscription = SubscribeEvent("UO.HitPointsChanged", args =>
{
    int current = (int)args[0]!;
    int previous = (int)args[1]!;
    UO.Print($"HP: {previous} -> {current}");
});
await WaitAsync(10_000);
```
