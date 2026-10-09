# UO.WarMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає чи запитує бойовий режим персонажа.

## Точний синтаксис

```text
UO.WarMode() -> Integer
UO.WarMode(mode:Integer) -> Unit
```

## Параметри

- `mode` — Необов'язковий Integer: 0 вимикає, будь-яке ненульове значення включає. Форма без аргументів лише читає.

## Повертає

Без аргументів Integer Boolean: 1 – поточний Player у бойовому режимі, 0 – мирний режим/ні Player. З mode - Unit, результату немає.

## Поведінка

- WarMode() читає Player.InWarMode локально. WarMode(mode) викликає GameActions.ToggleWarMode з вибраним режимом; без Player запит не виконується.
- Не надавайте результат форми з аргументом змінної. Негайне повторне читання не є підтвердженням мережі.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. WarMode

Читає чи запитує бойовий режим персонажа.

WarMode() читає Player.InWarMode локально. WarMode(mode) викликає GameActions.ToggleWarMode з вибраним режимом; без Player запит не виконується.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `WarMode`.

#### 2. WarMode

WarMode() читає Player.InWarMode локально. WarMode(mode) викликає GameActions.ToggleWarMode з вибраним режимом; без Player запит не виконується.

Без аргументів Integer Boolean: 1 – поточний Player у бойовому режимі, 0 – мирний режим/ні Player. З mode - Unit, результату немає.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `WarMode`.

Не надавайте результат форми з аргументом змінної. Негайне повторне читання не є підтвердженням мережі.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Читає чи запитує бойовий режим персонажа.
#
# Без аргументів Integer Boolean: 1 – поточний Player у бойовому режимі, 0 – мирний режим/ні
# Player. З mode - Unit, результату немає.

Sub Main()
    # Читає чи запитує бойовий режим персонажа.

    # Читає чи запитує бойовий режим персонажа.
    Dim active = UO.WarMode()
    UO.Print(active)
End Sub
```

**Пояснення параметрів і виконання:**

- Читає чи запитує бойовий режим персонажа.

### Явний варіант

```vb
# Явний варіант
#
# Читає чи запитує бойовий режим персонажа.
#
# Без аргументів Integer Boolean: 1 – поточний Player у бойовому режимі, 0 – мирний режим/ні
# Player. З mode - Unit, результату немає.

Sub Main()
    # WarMode() читає Player.InWarMode локально. WarMode(mode) викликає GameActions.ToggleWarMode з
    # вибраним режимом; без Player запит не виконується.

    # WarMode() читає Player.InWarMode локально. WarMode(mode) викликає GameActions.ToggleWarMode з вибраним режимом; без Player запит не виконується.
    UO.WarMode(1)
    UO.Wait(250)
    UO.Print(UO.WarMode())
End Sub
```

**Пояснення параметрів і виконання:**

- WarMode() читає Player.InWarMode локально. WarMode(mode) викликає GameActions.ToggleWarMode з вибраним режимом; без Player запит не виконується.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Читає чи запитує бойовий режим персонажа.
#
# Без аргументів Integer Boolean: 1 – поточний Player у бойовому режимі, 0 – мирний режим/ні
# Player. З mode - Unit, результату немає.

Sub Main()
    # Не надавайте результат форми з аргументом змінної. Негайне повторне читання не
    # є підтвердженням мережі.

    # Не надавайте результат форми з аргументом змінної. Негайне повторне читання не є підтвердженням мережі.
    Dim before = UO.WarMode()
    UO.WarMode(0)
    UO.Print(before)
End Sub
```

**Пояснення параметрів і виконання:**

- Не надавайте результат форми з аргументом змінної. Негайне повторне читання не є підтвердженням мережі.

---

[ru](API-UO-WarMode) · [en](API-UO-WarMode-en) · [uk](API-UO-WarMode-uk) · [de](API-UO-WarMode-de) · [fr](API-UO-WarMode-fr) · [it](API-UO-WarMode-it) · [es](API-UO-WarMode-es) · [zh-tw](API-UO-WarMode-zh-tw) · [ja](API-UO-WarMode-ja) · [ko](API-UO-WarMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
