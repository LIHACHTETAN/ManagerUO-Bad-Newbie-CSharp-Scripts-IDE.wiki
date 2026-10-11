[Українська](CSharp-Cancellation) · [Русский](RU-CSharp-Cancellation) · [English](EN-CSharp-Cancellation) · [Deutsch](DE-CSharp-Cancellation) · [Français](FR-CSharp-Cancellation) · [Italiano](IT-CSharp-Cancellation) · [Español](ES-CSharp-Cancellation) · [繁體中文](ZH-TW-CSharp-Cancellation) · [日本語](JA-CSharp-Cancellation) · [한국어](KO-CSharp-Cancellation)

# Отмена, пауза и фоновые сценарии

[Руководство C#](RU-CSharp-Language-Manual) · [Примеры UO](RU-Runtime-API-Alphabetical-Index)

`CancellationTokenSource` создаёт запрос отмены, `CancellationToken` передаётся операции. Отмена кооперативна: операция проверяет токен или передаёт его дальше. Встроенный сценарий получает `Cancellation`; для ожидания используется `WaitAsync`.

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

Остановку сценария не заменяйте бесконечным перехватом `OperationCanceledException`. Произвольный блокирующий вызов сторонней библиотеки не становится прерываемым только от наличия токена. Пауза и запрос отмены имеют разные цели: пауза сохраняет продолжение, отмена завершает выполнение.

Официальная документация: [Отмена, пауза и фоновые сценарии — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/cancel-an-async-task-or-a-list-of-tasks).

Запрос отмены кооперативен. `Task.Delay` без передачи `Cancellation`, ожидание сторонней задачи и библиотечный вызов без поддержки отмены могут продолжаться после нажатия `Stop`. После запроса отмены дальнейшие игровые действия этого выполнения запрещены; это не означает принудительного мгновенного завершения любого .NET-кода.
