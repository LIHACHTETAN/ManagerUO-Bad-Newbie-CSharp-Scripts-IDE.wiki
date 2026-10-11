# UO.Sound

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.Sound(object? arg0);
```

Воспроизводит звук по ID из ресурсов клиента.

## Параметры

- `soundId` — Integer ID звука ресурсов UO; не путь к WAV и не duration.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteLegacyManualAlias вызывает bridge.PlaySound, где RequireGameView("PlaySound").Audio.PlaySound(sound) выполняется на игровом потоке.
- Требуется открытое графическое окно с audio. Ошибка отсутствия GUI может прервать вызов; результат воспроизведения эта Unit-команда не возвращает. Для локального файла используйте PlayWav.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
