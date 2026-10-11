[Українська](CSharp-Async) · [Русский](RU-CSharp-Async) · [English](EN-CSharp-Async) · [Deutsch](DE-CSharp-Async) · [Français](FR-CSharp-Async) · [Italiano](IT-CSharp-Async) · [Español](ES-CSharp-Async) · [繁體中文](ZH-TW-CSharp-Async) · [日本語](JA-CSharp-Async) · [한국어](KO-CSharp-Async)

# async, await, Task та ValueTask

[Посібник C#](CSharp-Language-Manual) · [Приклади UO](Runtime-API-Alphabetical-Index)

`async` дозволяє `await` усередині методу. `await` очікує завершення операції та продовжує виконання без обов'язкового створення нового потоку. `Task` представляє завершення операції, `Task<T>` — завершення та результат. Асинхронний метод виконує синхронну частину до першого незавершеного очікування.




<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
async System.Threading.Tasks.Task<int> ReadAsync()
{
    await System.Threading.Tasks.Task.Delay(1);
    return 7;
}
System.Console.WriteLine(await ReadAsync());
```

Результат:

```text
7
```

<!-- SIMPLE-CSharp-END -->

```csharp
async Task<int> CalculateAsync(int value)
{
    await WaitAsync(10);
    return value * 2;
}
int result = await CalculateAsync(21);
UO.Print(result.ToString());
```

```csharp
Task<int> FirstAsync() => Task.FromResult(2);
Task<int> SecondAsync() => Task.FromResult(3);
int[] results = await Task.WhenAll(FirstAsync(), SecondAsync());
UO.Print(results.Sum().ToString());
```

`Task.WhenAll` чекає на всі завдання, `WhenAny` — першу, що завершилася. Інші завдання при `WhenAny` не скасовуються автоматично. `ValueTask` корисний у спеціальних API і має обмеження на повторне очікування. Уникайте `.Wait()` та `.Result` в асинхронному ланцюжку; чекайте через `await`.

Офіційна документація: [async, await, Task та ValueTask — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/).

