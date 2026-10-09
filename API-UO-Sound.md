# UO.Sound

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Воспроизводит звук по ID из ресурсов клиента.

## Точный синтаксис

```text
UO.Sound(soundId:Any) -> Unit
```

## Параметры

- `soundId` — Integer ID звука ресурсов UO; не путь к WAV и не duration.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteLegacyManualAlias вызывает bridge.PlaySound, где RequireGameView("PlaySound").Audio.PlaySound(sound) выполняется на игровом потоке.
- Требуется открытое графическое окно с audio. Ошибка отсутствия GUI может прервать вызов; результат воспроизведения эта Unit-команда не возвращает. Для локального файла используйте PlayWav.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteLegacyManualAlias

Воспроизводит звук по ID из ресурсов клиента.

ExecuteLegacyManualAlias вызывает bridge.PlaySound, где RequireGameView("PlaySound").Audio.PlaySound(sound) выполняется на игровом потоке.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. PlaySound

ExecuteLegacyManualAlias вызывает bridge.PlaySound, где RequireGameView("PlaySound").Audio.PlaySound(sound) выполняется на игровом потоке.

Требуется открытое графическое окно с audio. Ошибка отсутствия GUI может прервать вызов; результат воспроизведения эта Unit-команда не возвращает. Для локального файла используйте PlayWav.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `PlaySound`.

#### 3. RequireGameView

Требуется открытое графическое окно с audio. Ошибка отсутствия GUI может прервать вызов; результат воспроизведения эта Unit-команда не возвращает. Для локального файла используйте PlayWav.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `RequireGameView`.

Требуется открытое графическое окно с audio. Ошибка отсутствия GUI может прервать вызов; результат воспроизведения эта Unit-команда не возвращает. Для локального файла используйте PlayWav.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Воспроизводит звук по ID из ресурсов клиента.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Воспроизводит звук по ID из ресурсов клиента.

    # Воспроизводит звук по ID из ресурсов клиента.
    UO.Sound(0x0040)
End Sub
```

**Разбор параметров и выполнения:**

- Воспроизводит звук по ID из ресурсов клиента.

### Явный вариант

```vb
# Явный вариант
#
# Воспроизводит звук по ID из ресурсов клиента.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # ExecuteLegacyManualAlias вызывает bridge.PlaySound, где
    # RequireGameView("PlaySound").Audio.PlaySound(sound) выполняется на игровом потоке.

    # ExecuteLegacyManualAlias вызывает bridge.PlaySound, где RequireGameView("PlaySound").Audio.PlaySound(sound) выполняется на игровом потоке.
    Dim soundId = 0x0040
    UO.Sound(soundId)
End Sub
```

**Разбор параметров и выполнения:**

- ExecuteLegacyManualAlias вызывает bridge.PlaySound, где RequireGameView("PlaySound").Audio.PlaySound(sound) выполняется на игровом потоке.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Воспроизводит звук по ID из ресурсов клиента.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Требуется открытое графическое окно с audio. Ошибка отсутствия GUI может прервать вызов;
    # результат воспроизведения эта Unit-команда не возвращает. Для локального файла используйте
    # PlayWav.

    # Требуется открытое графическое окно с audio. Ошибка отсутствия GUI может прервать вызов; результат воспроизведения эта Unit-команда не возвращает. Для локального файла используйте PlayWav.
    UO.Sound(0x0040)
    UO.Wait(250)
    UO.Print("Sound request made")
End Sub
```

**Разбор параметров и выполнения:**

- Требуется открытое графическое окно с audio. Ошибка отсутствия GUI может прервать вызов; результат воспроизведения эта Unit-команда не возвращает. Для локального файла используйте PlayWav.

---

[ru](API-UO-Sound) · [en](API-UO-Sound-en) · [uk](API-UO-Sound-uk) · [de](API-UO-Sound-de) · [fr](API-UO-Sound-fr) · [it](API-UO-Sound-it) · [es](API-UO-Sound-es) · [zh-tw](API-UO-Sound-zh-tw) · [ja](API-UO-Sound-ja) · [ko](API-UO-Sound-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
