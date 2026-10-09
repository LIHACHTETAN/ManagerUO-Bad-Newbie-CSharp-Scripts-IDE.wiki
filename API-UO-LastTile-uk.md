# UO.LastTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає збережену останню tile-мету.

## Точний синтаксис

```text
UO.LastTile() -> String
UO.LastTile(index:Any) -> Integer
```

## Параметри

- `index` — Додатковий Integer 0..3: 0=graphic, 1=X, 2=Y, 3=Z. Поза діапазоном - 0. Без індексу повертається рядок всього запису.

## Повертає

Без аргументів String "graphic X Y Z" із десятковими полями; з index - Integer одного поля. Відсутній/короткий запис доповнюється нулями.

## Поведінка

- NormalizeLastTile доповнює поля, що бракують, до чотирьох. Рядок не містить map/hue/serial. Значення 0 може означати реальний graphic/координату чи відсутність поля.
- Команда тільки читає збережену tile-мету; не створює target і вибирає нову клітину. WaitTargetTile("lasttile") використовує окрему перевірку наявності запису.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. LastTile

Читає збережену останню tile-мету.

NormalizeLastTile доповнює поля, що бракують, до чотирьох. Рядок не містить map/hue/serial. Значення 0 може означати реальний graphic/координату чи відсутність поля.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `LastTile`.

#### 2. NormalizeLastTile

NormalizeLastTile доповнює поля, що бракують, до чотирьох. Рядок не містить map/hue/serial. Значення 0 може означати реальний graphic/координату чи відсутність поля.

Команда тільки читає збережену tile-мету; не створює target і вибирає нову клітину. WaitTargetTile("lasttile") використовує окрему перевірку наявності запису.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `NormalizeLastTile`.

#### 3. LastTile

Команда тільки читає збережену tile-мету; не створює target і вибирає нову клітину. WaitTargetTile("lasttile") використовує окрему перевірку наявності запису.

Без аргументів String "graphic X Y Z" із десятковими полями; з index - Integer одного поля. Відсутній/короткий запис доповнюється нулями.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `LastTile`.

Команда тільки читає збережену tile-мету; не створює target і вибирає нову клітину. WaitTargetTile("lasttile") використовує окрему перевірку наявності запису.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Читає збережену останню tile-мету.
#
# Без аргументів String "graphic X Y Z" із десятковими полями; з index - Integer одного поля.
# Відсутній/короткий запис доповнюється нулями.

Sub Main()
    # Читає збережену останню tile-мету.

    # Читає збережену останню tile-мету.
    UO.Print(UO.LastTile())
End Sub
```

**Пояснення параметрів і виконання:**

- Читає збережену останню tile-мету.

### Явний варіант

```vb
# Явний варіант
#
# Читає збережену останню tile-мету.
#
# Без аргументів String "graphic X Y Z" із десятковими полями; з index - Integer одного поля.
# Відсутній/короткий запис доповнюється нулями.

Sub Main()
    # NormalizeLastTile доповнює поля, що бракують, до чотирьох. Рядок не містить map/hue/serial.
    # Значення 0 може означати реальний graphic/координату чи відсутність поля.

    # NormalizeLastTile доповнює поля, що бракують, до чотирьох. Рядок не містить map/hue/serial. Значення 0 може означати реальний graphic/координату чи відсутність поля.
    UO.Print(UO.LastTile(1))
    UO.Print(UO.LastTile(2))
    UO.Print(UO.LastTile(3))
End Sub
```

**Пояснення параметрів і виконання:**

- NormalizeLastTile доповнює поля, що бракують, до чотирьох. Рядок не містить map/hue/serial. Значення 0 може означати реальний graphic/координату чи відсутність поля.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Читає збережену останню tile-мету.
#
# Без аргументів String "graphic X Y Z" із десятковими полями; з index - Integer одного поля.
# Відсутній/короткий запис доповнюється нулями.

Sub Main()
    # Команда тільки читає збережену tile-мету; не створює target і вибирає нову клітину.
    # WaitTargetTile("lasttile") використовує окрему перевірку наявності запису.

    # Команда тільки читає збережену tile-мету; не створює target і вибирає нову клітину. WaitTargetTile("lasttile") використовує окрему перевірку наявності запису.
    Dim graphic = UO.LastTile(0)
    Dim x = UO.LastTile(1)
    Dim y = UO.LastTile(2)
    Dim z = UO.LastTile(3)
    UO.Print(STR(graphic) & " " & STR(x) & " " & STR(y) & " " & STR(z))
End Sub
```

**Пояснення параметрів і виконання:**

- Команда тільки читає збережену tile-мету; не створює target і вибирає нову клітину. WaitTargetTile("lasttile") використовує окрему перевірку наявності запису.

---

[ru](API-UO-LastTile) · [en](API-UO-LastTile-en) · [uk](API-UO-LastTile-uk) · [de](API-UO-LastTile-de) · [fr](API-UO-LastTile-fr) · [it](API-UO-LastTile-it) · [es](API-UO-LastTile-es) · [zh-tw](API-UO-LastTile-zh-tw) · [ja](API-UO-LastTile-ja) · [ko](API-UO-LastTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
