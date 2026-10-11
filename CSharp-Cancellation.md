[Українська](CSharp-Cancellation) · [Русский](RU-CSharp-Cancellation) · [English](EN-CSharp-Cancellation) · [Deutsch](DE-CSharp-Cancellation) · [Français](FR-CSharp-Cancellation) · [Italiano](IT-CSharp-Cancellation) · [Español](ES-CSharp-Cancellation) · [繁體中文](ZH-TW-CSharp-Cancellation) · [日本語](JA-CSharp-Cancellation) · [한국어](KO-CSharp-Cancellation)

# Скасування, пауза та фонові сценарії

[Посібник C#](CSharp-Language-Manual) · [Приклади UO](Runtime-API-Alphabetical-Index)

`CancellationTokenSource` створює запит скасування, `CancellationToken` передається операції. Скасування кооперативне: операція перевіряє токен або передає його далі. Вбудований сценарій отримує `Cancellation`; для очікування використовується `WaitAsync`.




<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.csx)

Збережіть цей приклад окремо як `Example.csx`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.csx`:

```csharp
Cancellation.ThrowIfCancellationRequested();
await WaitAsync(10);
UO.Print("Done");
```

Скасування кооперативне: перевірка токена та WaitAsync реагують на Stop; сторонній код без підтримки скасування може продовжити роботу.

Результат:

```text
Done
```

<!-- SIMPLE-CSharp-END -->

```csharp
for (int i = 0; i < 3; i++)
{
    Cancellation.ThrowIfCancellationRequested();
    await WaitAsync(100);
    UO.Print($"Tick {i}");
}
```

```csharp
{
    using var timeout = new CancellationTokenSource(TimeSpan.FromSeconds(1));
    using var linked = CancellationTokenSource.CreateLinkedTokenSource(Cancellation, timeout.Token);
    try
    {
        await Task.Delay(10, linked.Token);
        UO.Print("Operation completed");
    }
    catch (OperationCanceledException) when (timeout.IsCancellationRequested)
    {
        UO.Print("Local timeout");
    }
}
```

Зупинку сценарію не замінюйте нескінченним перехопленням `OperationCanceledException`. Довільний блокуючий виклик сторонньої бібліотеки не переривається тільки від наявності токена. Пауза та запит скасування мають різні цілі: пауза зберігає продовження, скасування завершує виконання.

Офіційна документація: [Скасування, пауза та фонові сценарії – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/cancel-an-async-task-or-a-list-of-tasks).

Запит скасування кооперативний. `Task.Delay` без передачі `Cancellation`, очікування стороннього завдання та бібліотечний виклик без підтримки скасування можуть продовжуватися після натискання `Stop`. Після запиту про скасування подальші ігрові дії цього виконання заборонені; це означає примусового миттєвого завершення будь-якого .NET-коду.

