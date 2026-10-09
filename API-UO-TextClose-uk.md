# UO.TextClose

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Закриває локальне вікно тексту, зберігаючи буфер.

## Точний синтаксис

```text
UO.TextClose() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Задає _textWindowOpen=false та Dispose існуючого YokoTextWindowGump. Список _textWindow не очищується; TextOpen знову покаже рядок.
- Дія відноситься до локального інтерфейсу/буфера; мережного повідомлення та серверного підтвердження немає.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. TextClose

Закриває локальне вікно тексту, зберігаючи буфер.

Задає _textWindowOpen=false та Dispose існуючого YokoTextWindowGump. Список _textWindow не очищується; TextOpen знову покаже рядок.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `TextClose`.

#### 2. TextClose

Задає _textWindowOpen=false та Dispose існуючого YokoTextWindowGump. Список _textWindow не очищується; TextOpen знову покаже рядок.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `TextClose`.

Дія відноситься до локального інтерфейсу/буфера; мережного повідомлення та серверного підтвердження немає.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Закриває локальне вікно тексту, зберігаючи буфер.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Закриває локальне вікно тексту, зберігаючи буфер.

    # Закриває локальне вікно тексту, зберігаючи буфер.
    UO.TextClose()
End Sub
```

**Пояснення параметрів і виконання:**

- Закриває локальне вікно тексту, зберігаючи буфер.

### Явний варіант

```vb
# Явний варіант
#
# Закриває локальне вікно тексту, зберігаючи буфер.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Задає _textWindowOpen=false та Dispose існуючого YokoTextWindowGump. Список _textWindow не
    # очищується; TextOpen знову покаже рядок.

    # Задає _textWindowOpen=false та Dispose існуючого YokoTextWindowGump. Список _textWindow не очищується; TextOpen знову покаже рядок.
    UO.TextPrint("Retained line")
    UO.TextClose()
End Sub
```

**Пояснення параметрів і виконання:**

- Задає _textWindowOpen=false та Dispose існуючого YokoTextWindowGump. Список _textWindow не очищується; TextOpen знову покаже рядок.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Закриває локальне вікно тексту, зберігаючи буфер.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Дія відноситься до локального інтерфейсу/буфера; мережевого повідомлення та серверного
    # підтвердження немає.

    # Дія відноситься до локального інтерфейсу/буфера; мережного повідомлення та серверного підтвердження немає.
    UO.TextPrint("Retained line")
    UO.TextClose()
    UO.Wait(250)
    UO.TextOpen()
End Sub
```

**Пояснення параметрів і виконання:**

- Дія відноситься до локального інтерфейсу/буфера; мережного повідомлення та серверного підтвердження немає.

---

[ru](API-UO-TextClose) · [en](API-UO-TextClose-en) · [uk](API-UO-TextClose-uk) · [de](API-UO-TextClose-de) · [fr](API-UO-TextClose-fr) · [it](API-UO-TextClose-it) · [es](API-UO-TextClose-es) · [zh-tw](API-UO-TextClose-zh-tw) · [ja](API-UO-TextClose-ja) · [ko](API-UO-TextClose-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
