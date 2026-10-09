# UO.KeyPress

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Синтезирует одно или несколько нажатий virtual-key.

## Точный синтаксис

```text
UO.KeyPress(key:Integer) -> Unit
UO.KeyPress(key:Integer, count:Integer) -> Unit
UO.KeyPress(key:Integer, count:Integer, delay:Integer) -> Unit
```

## Параметры

- `key` — Integer virtual-key Windows, приводится к byte. Это не строка символа и не ID target.
- `count` — Необязательное число повторов, по умолчанию 1. 0/отрицательное — ни одного нажатия и ожидания.
- `delay` — Необязательная пауза миллисекунд после каждого нажатия, включая последнее; по умолчанию 105. Передаётся bridge.Wait без дополнительного ограничения этой функцией.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Press пересылает все формы KeyPress. KeyPress выполняет цикл count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge отправляет user32 keybd_event вниз/вверх.
- Требуется открытое графическое ClassicUO с фокусом ввода; иначе RequireGameInput бросает ошибку. Нажатие обрабатывает текущий интерфейс/макрос, результат серверной команды не возвращается.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. KeyPress

Синтезирует одно или несколько нажатий virtual-key.

Press пересылает все формы KeyPress. KeyPress выполняет цикл count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge отправляет user32 keybd_event вниз/вверх.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `KeyPress`.

#### 2. KeyPress

Press пересылает все формы KeyPress. KeyPress выполняет цикл count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge отправляет user32 keybd_event вниз/вверх.

Требуется открытое графическое ClassicUO с фокусом ввода; иначе RequireGameInput бросает ошибку. Нажатие обрабатывает текущий интерфейс/макрос, результат серверной команды не возвращается.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `KeyPress`.

#### 3. KeyPress

Требуется открытое графическое ClassicUO с фокусом ввода; иначе RequireGameInput бросает ошибку. Нажатие обрабатывает текущий интерфейс/макрос, результат серверной команды не возвращается.

Требуется открытое графическое ClassicUO с фокусом ввода; иначе RequireGameInput бросает ошибку. Нажатие обрабатывает текущий интерфейс/макрос, результат серверной команды не возвращается.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `KeyPress`.

#### 4. RequireGameInput

Требуется открытое графическое ClassicUO с фокусом ввода; иначе RequireGameInput бросает ошибку. Нажатие обрабатывает текущий интерфейс/макрос, результат серверной команды не возвращается.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `RequireGameInput`.

Требуется открытое графическое ClassicUO с фокусом ввода; иначе RequireGameInput бросает ошибку. Нажатие обрабатывает текущий интерфейс/макрос, результат серверной команды не возвращается.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Синтезирует одно или несколько нажатий virtual-key.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Синтезирует одно или несколько нажатий virtual-key.

    # Синтезирует одно или несколько нажатий virtual-key.
    UO.KeyPress(0x70)
End Sub
```

**Разбор параметров и выполнения:**

- Синтезирует одно или несколько нажатий virtual-key.

### Явный вариант

```vb
# Явный вариант
#
# Синтезирует одно или несколько нажатий virtual-key.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Press пересылает все формы KeyPress. KeyPress выполняет цикл count>0: bridge.KeyPress(key),
    # bridge.Wait(delay), count--. Bridge отправляет user32 keybd_event вниз/вверх.

    # Press пересылает все формы KeyPress. KeyPress выполняет цикл count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge отправляет user32 keybd_event вниз/вверх.
    UO.KeyPress(0x70, 2, 250)
End Sub
```

**Разбор параметров и выполнения:**

- Press пересылает все формы KeyPress. KeyPress выполняет цикл count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge отправляет user32 keybd_event вниз/вверх.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Синтезирует одно или несколько нажатий virtual-key.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Требуется открытое графическое ClassicUO с фокусом ввода; иначе RequireGameInput бросает
    # ошибку. Нажатие обрабатывает текущий интерфейс/макрос, результат серверной команды не
    # возвращается.

    # Требуется открытое графическое ClassicUO с фокусом ввода; иначе RequireGameInput бросает ошибку. Нажатие обрабатывает текущий интерфейс/макрос, результат серверной команды не возвращается.
    UO.KeyPress(0x70, 0)
    UO.Print("Zero count sends no key")
End Sub
```

**Разбор параметров и выполнения:**

- Требуется открытое графическое ClassicUO с фокусом ввода; иначе RequireGameInput бросает ошибку. Нажатие обрабатывает текущий интерфейс/макрос, результат серверной команды не возвращается.

---

[ru](API-UO-KeyPress) · [en](API-UO-KeyPress-en) · [uk](API-UO-KeyPress-uk) · [de](API-UO-KeyPress-de) · [fr](API-UO-KeyPress-fr) · [it](API-UO-KeyPress-it) · [es](API-UO-KeyPress-es) · [zh-tw](API-UO-KeyPress-zh-tw) · [ja](API-UO-KeyPress-ja) · [ko](API-UO-KeyPress-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
