[Українська](CSharp-Events) · [Русский](RU-CSharp-Events) · [English](EN-CSharp-Events) · [Deutsch](DE-CSharp-Events) · [Français](FR-CSharp-Events) · [Italiano](IT-CSharp-Events) · [Español](ES-CSharp-Events) · [繁體中文](ZH-TW-CSharp-Events) · [日本語](JA-CSharp-Events) · [한국어](KO-CSharp-Events)

# События и обработчики

[Руководство C#](RU-CSharp-Language-Manual) · [Примеры UO](RU-Runtime-API-Alphabetical-Index)

`event` позволяет подписывать обработчики через `+=` и удалять через `-=`. Вызов события выполняет объявивший его тип. Обработчик с внешним владельцем удерживает подписчика, поэтому подписку нужно завершать, когда она больше не нужна.


[События игрового клиента](RU-CSharp-Events#uo-client-events)






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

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

Эти примеры описывают события собственных C#-классов. Игровые события предоставляются отдельно API хоста; их имена, аргументы и жизненный цикл должны соответствовать документации конкретного события.

Официальная документация: [События и обработчики — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/events/).

<a name="uo-client-events"></a>
## События игрового клиента

Подпишитесь через `SubscribeEvent`. Обработчик получает массив аргументов в указанном порядке.

```csharp
IDisposable SubscribeEvent(string name, Action<object?[]> handler);
IDisposable SubscribeEvent(string name, Func<object?[], Task> handler);
```

<a name="uo-journalentry"></a>
### UO.JournalEntry

`string text, int serial, string name, int hue`. Новая запись игрового журнала. serial содержит 32 бита серийного номера говорящего, hue — цвет текста.

<a name="uo-hitpointschanged"></a>
### UO.HitPointsChanged

`int current, int previous`. Изменились очки здоровья текущего персонажа.

<a name="uo-manachanged"></a>
### UO.ManaChanged

`int current, int previous`. Изменилась мана текущего персонажа.

<a name="uo-staminachanged"></a>
### UO.StaminaChanged

`int current, int previous`. Изменилась выносливость текущего персонажа.

<a name="uo-connectionchanged"></a>
### UO.ConnectionChanged

`int online`. Персонаж вошёл в игровой мир или вышел из него. 1 — в игре, 0 — вне игры.

Подписка получает новые события. Начальные значения и старые записи журнала не воспроизводятся. После смены персонажа его показатели становятся новой точкой отсчёта. `using` снимает подписку при выходе из блока.

### Пример подписки на изменение здоровья

```csharp
using var subscription = SubscribeEvent("UO.HitPointsChanged", args =>
{
    int current = (int)args[0]!;
    int previous = (int)args[1]!;
    UO.Print($"HP: {previous} -> {current}");
});
await WaitAsync(10_000);
```
