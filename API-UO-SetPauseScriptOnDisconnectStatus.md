# UO.SetPauseScriptOnDisconnectStatus

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.SetPauseScriptOnDisconnectStatus(object? arg0);
```

Меняет правило паузы скриптов при потере соединения.

## Параметры

- `Value` — 0 выключает; любое ненулевое целое включает.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- SetPauseScriptOnDisconnectStatus задаёт _manager.PauseScriptsOnDisconnect = enabled != 0. Уже запущенные скрипты не получают здесь команду PauseResumeScript.
- Меняет настройку клиента. Значение не является результатом проверки соединения и не подтверждает обработку сервером.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
