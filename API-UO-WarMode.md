# UO.WarMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает или запрашивает боевой режим персонажа.

## Точный синтаксис

```text
UO.WarMode() -> Integer
UO.WarMode(mode:Integer) -> Unit
```

## Параметры

- `mode` — Необязательный Integer: 0 выключает, любое ненулевое значение включает. Форма без аргументов только читает.

## Возвращает

Без аргументов Integer Boolean: 1 — текущий Player в боевом режиме, 0 — мирный режим/нет Player. С mode — Unit, результата нет.

## Поведение

- WarMode() читает Player.InWarMode локально. WarMode(mode) вызывает GameActions.ToggleWarMode с выбранным режимом; без Player запрос не выполняется.
- Не присваивайте результат формы с аргументом переменной. Немедленное повторное чтение не является сетевым подтверждением.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. WarMode

Читает или запрашивает боевой режим персонажа.

WarMode() читает Player.InWarMode локально. WarMode(mode) вызывает GameActions.ToggleWarMode с выбранным режимом; без Player запрос не выполняется.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WarMode`.

#### 2. WarMode

WarMode() читает Player.InWarMode локально. WarMode(mode) вызывает GameActions.ToggleWarMode с выбранным режимом; без Player запрос не выполняется.

Без аргументов Integer Boolean: 1 — текущий Player в боевом режиме, 0 — мирный режим/нет Player. С mode — Unit, результата нет.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `WarMode`.

Не присваивайте результат формы с аргументом переменной. Немедленное повторное чтение не является сетевым подтверждением.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Читает или запрашивает боевой режим персонажа.
#
# Без аргументов Integer Boolean: 1 — текущий Player в боевом режиме, 0 — мирный режим/нет
# Player. С mode — Unit, результата нет.

Sub Main()
    # Читает или запрашивает боевой режим персонажа.

    # Читает или запрашивает боевой режим персонажа.
    Dim active = UO.WarMode()
    UO.Print(active)
End Sub
```

**Разбор параметров и выполнения:**

- Читает или запрашивает боевой режим персонажа.

### Явный вариант

```vb
# Явный вариант
#
# Читает или запрашивает боевой режим персонажа.
#
# Без аргументов Integer Boolean: 1 — текущий Player в боевом режиме, 0 — мирный режим/нет
# Player. С mode — Unit, результата нет.

Sub Main()
    # WarMode() читает Player.InWarMode локально. WarMode(mode) вызывает GameActions.ToggleWarMode с
    # выбранным режимом; без Player запрос не выполняется.

    # WarMode() читает Player.InWarMode локально. WarMode(mode) вызывает GameActions.ToggleWarMode с выбранным режимом; без Player запрос не выполняется.
    UO.WarMode(1)
    UO.Wait(250)
    UO.Print(UO.WarMode())
End Sub
```

**Разбор параметров и выполнения:**

- WarMode() читает Player.InWarMode локально. WarMode(mode) вызывает GameActions.ToggleWarMode с выбранным режимом; без Player запрос не выполняется.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Читает или запрашивает боевой режим персонажа.
#
# Без аргументов Integer Boolean: 1 — текущий Player в боевом режиме, 0 — мирный режим/нет
# Player. С mode — Unit, результата нет.

Sub Main()
    # Не присваивайте результат формы с аргументом переменной. Немедленное повторное чтение не
    # является сетевым подтверждением.

    # Не присваивайте результат формы с аргументом переменной. Немедленное повторное чтение не является сетевым подтверждением.
    Dim before = UO.WarMode()
    UO.WarMode(0)
    UO.Print(before)
End Sub
```

**Разбор параметров и выполнения:**

- Не присваивайте результат формы с аргументом переменной. Немедленное повторное чтение не является сетевым подтверждением.

---

[ru](API-UO-WarMode) · [en](API-UO-WarMode-en) · [uk](API-UO-WarMode-uk) · [de](API-UO-WarMode-de) · [fr](API-UO-WarMode-fr) · [it](API-UO-WarMode-it) · [es](API-UO-WarMode-es) · [zh-tw](API-UO-WarMode-zh-tw) · [ja](API-UO-WarMode-ja) · [ko](API-UO-WarMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
