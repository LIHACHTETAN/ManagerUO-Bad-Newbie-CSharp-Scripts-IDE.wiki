# UO.IsMineTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Перевіряє ознаки клітини за локальними даними картки.

## Точний синтаксис

```text
UO.IsMineTile(x:Any, y:Any) -> Integer
```

## Параметри

- `x` — Integer X клітини поточної карти; світова координата, що не екранний піксель.
- `y` — Integer Y клітини поточної карти; світова координата, що не екранний піксель.

## Повертає

Integer Boolean: 1 - знайдений об'єкт, що відповідає умові; 0 — такого об'єкта немає або клітка/картка недоступна.

## Поведінка

- AnyTileAt обходить TNext-ланцюжок завантаженої клітини. Умова IsMineTile: Static/Multi з StaticFilters.IsRock або ім'ям, що містить cave, mountain або rock без урахування регістру.
- Перевірка визначає локальні tiledata/фільтри. Вона не обіцяє наявність ресурсу, що добувається, прохідність, дальність або дозвіл сервера на видобуток.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. IsMineTile

Перевіряє ознаки клітини за локальними даними картки.

AnyTileAt обходить TNext-ланцюжок завантаженої клітини. Умова IsMineTile: Static/Multi з StaticFilters.IsRock або ім'ям, що містить cave, mountain або rock без урахування регістру.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `IsMineTile`.

#### 2. IsMineTile

AnyTileAt обходить TNext-ланцюжок завантаженої клітини. Умова IsMineTile: Static/Multi з StaticFilters.IsRock або ім'ям, що містить cave, mountain або rock без урахування регістру.

Перевірка визначає локальні tiledata/фільтри. Вона не обіцяє наявність ресурсу, що добувається, прохідність, дальність або дозвіл сервера на видобуток.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `IsMineTile`.

#### 3. AnyTileAt

Перевірка визначає локальні tiledata/фільтри. Вона не обіцяє наявність ресурсу, що добувається, прохідність, дальність або дозвіл сервера на видобуток.

Integer Boolean: 1 - знайдений об'єкт, що відповідає умові; 0 — такого об'єкта немає або клітка/картка недоступна.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `AnyTileAt`.

Перевірка визначає локальні tiledata/фільтри. Вона не обіцяє наявність ресурсу, що добувається, прохідність, дальність або дозвіл сервера на видобуток.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Перевіряє ознаки клітини за локальними даними картки.
#
# Integer Boolean: 1 - знайдений об'єкт, що відповідає умові; 0 — такого об'єкта немає
# клітка/картка недоступна.

Sub Main()
    # Перевіряє ознаки клітини за локальними даними картки.

    # Перевіряє ознаки клітини за локальними даними картки.
    UO.Print(UO.IsMineTile(UO.GetX(), UO.GetY()))
End Sub
```

**Пояснення параметрів і виконання:**

- Перевіряє ознаки клітини за локальними даними картки.

### Явний варіант

```vb
# Явний варіант
#
# Перевіряє ознаки клітини за локальними даними картки.
#
# Integer Boolean: 1 - знайдений об'єкт, що відповідає умові; 0 — такого об'єкта немає
# клітка/картка недоступна.

Sub Main()
    # AnyTileAt обходить TNext-ланцюжок завантаженої клітини. Умова IsMineTile: Static/Multi з
    # StaticFilters.IsRock або ім'ям, що містить cave, mountain або rock без урахування регістру.

    # AnyTileAt обходить TNext-ланцюжок завантаженої клітини. Умова IsMineTile: Static/Multi з StaticFilters.IsRock або ім'ям, що містить cave, mountain або rock без урахування регістру.
    Dim x = UO.GetX() + 1
    Dim y = UO.GetY()
    If UO.IsMineTile(x, y) Then
        UO.Print("Local tile predicate matched")
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- AnyTileAt обходить TNext-ланцюжок завантаженої клітини. Умова IsMineTile: Static/Multi з StaticFilters.IsRock або ім'ям, що містить cave, mountain або rock без урахування регістру.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Перевіряє ознаки клітини за локальними даними картки.
#
# Integer Boolean: 1 - знайдений об'єкт, що відповідає умові; 0 — такого об'єкта немає
# клітка/картка недоступна.

Sub Main()
    # Перевірка визначає локальні tiledata/фільтри. Вона не обіцяє наявність ресурсу, що видобувається,
    # прохідність, дальність чи дозвіл сервера на видобуток.

    # Перевірка визначає локальні tiledata/фільтри. Вона не обіцяє наявність ресурсу, що добувається, прохідність, дальність або дозвіл сервера на видобуток.
    Dim x = UO.GetX()
    Dim y = UO.GetY()
    Dim before = UO.IsMineTile(x, y)
    UO.Wait(500)
    UO.Print(before = UO.IsMineTile(x, y))
End Sub
```

**Пояснення параметрів і виконання:**

- Перевірка визначає локальні tiledata/фільтри. Вона не обіцяє наявність ресурсу, що добувається, прохідність, дальність або дозвіл сервера на видобуток.

---

[ru](API-UO-IsMineTile) · [en](API-UO-IsMineTile-en) · [uk](API-UO-IsMineTile-uk) · [de](API-UO-IsMineTile-de) · [fr](API-UO-IsMineTile-fr) · [it](API-UO-IsMineTile-it) · [es](API-UO-IsMineTile-es) · [zh-tw](API-UO-IsMineTile-zh-tw) · [ja](API-UO-IsMineTile-ja) · [ko](API-UO-IsMineTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
