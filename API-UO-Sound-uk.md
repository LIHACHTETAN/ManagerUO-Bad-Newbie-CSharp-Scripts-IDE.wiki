# UO.Sound

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Відтворює звук ID з ресурсів клієнта.

## Точний синтаксис

```text
UO.Sound(soundId:Any) -> Unit
```

## Параметри

- `soundId` — Integer ID звуку ресурсів UO; не шлях до WAV та не duration.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- ExecuteLegacyManualAlias викликає bridge.PlaySound, де RequireGameView("PlaySound").Audio.PlaySound(sound) виконується на ігровому потоці.
- Потрібне відкрите графічне вікно із audio. Помилка відсутності GUI може призупинити виклик; результат відтворення ця команда Unit не повертає. Для локального файлу використовуйте PlayWav.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteLegacyManualAlias

Відтворює звук ID з ресурсів клієнта.

ExecuteLegacyManualAlias викликає bridge.PlaySound, де RequireGameView("PlaySound").Audio.PlaySound(sound) виконується на ігровому потоці.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

#### 2. PlaySound

ExecuteLegacyManualAlias викликає bridge.PlaySound, де RequireGameView("PlaySound").Audio.PlaySound(sound) виконується на ігровому потоці.

Потрібне відкрите графічне вікно із audio. Помилка відсутності GUI може призупинити виклик; результат відтворення ця команда Unit не повертає. Для локального файлу використовуйте PlayWav.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `PlaySound`.

#### 3. RequireGameView

Потрібне відкрите графічне вікно із audio. Помилка відсутності GUI може призупинити виклик; результат відтворення ця команда Unit не повертає. Для локального файлу використовуйте PlayWav.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `RequireGameView`.

Потрібне відкрите графічне вікно із audio. Помилка відсутності GUI може призупинити виклик; результат відтворення ця команда Unit не повертає. Для локального файлу використовуйте PlayWav.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Відтворює звук ID з ресурсів клієнта.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Відтворює звук ID з ресурсів клієнта.

    # Відтворює звук ID з ресурсів клієнта.
    UO.Sound(0x0040)
End Sub
```

**Пояснення параметрів і виконання:**

- Відтворює звук ID з ресурсів клієнта.

### Явний варіант

```vb
# Явний варіант
#
# Відтворює звук ID з ресурсів клієнта.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # ExecuteLegacyManualAlias викликає bridge.PlaySound, де
    # RequireGameView("PlaySound").Audio.PlaySound(sound) виконується на ігровому потоці.

    # ExecuteLegacyManualAlias викликає bridge.PlaySound, де RequireGameView("PlaySound").Audio.PlaySound(sound) виконується на ігровому потоці.
    Dim soundId = 0x0040
    UO.Sound(soundId)
End Sub
```

**Пояснення параметрів і виконання:**

- ExecuteLegacyManualAlias викликає bridge.PlaySound, де RequireGameView("PlaySound").Audio.PlaySound(sound) виконується на ігровому потоці.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Відтворює звук ID з ресурсів клієнта.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Потрібне відкрите графічне вікно із audio. Помилка відсутності GUI може призупинити виклик;
    # результат відтворення ця команда Unit не повертає. Для локального файлу використовуйте
    # PlayWav.

    # Потрібне відкрите графічне вікно із audio. Помилка відсутності GUI може призупинити виклик; результат відтворення ця команда Unit не повертає. Для локального файлу використовуйте PlayWav.
    UO.Sound(0x0040)
    UO.Wait(250)
    UO.Print("Sound request made")
End Sub
```

**Пояснення параметрів і виконання:**

- Потрібне відкрите графічне вікно із audio. Помилка відсутності GUI може призупинити виклик; результат відтворення ця команда Unit не повертає. Для локального файлу використовуйте PlayWav.

---

[ru](API-UO-Sound) · [en](API-UO-Sound-en) · [uk](API-UO-Sound-uk) · [de](API-UO-Sound-de) · [fr](API-UO-Sound-fr) · [it](API-UO-Sound-it) · [es](API-UO-Sound-es) · [zh-tw](API-UO-Sound-zh-tw) · [ja](API-UO-Sound-ja) · [ko](API-UO-Sound-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
