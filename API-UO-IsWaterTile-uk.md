# UO.IsWaterTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Перевіряє ознаки клітини за локальними даними картки.

## Точний синтаксис

```text
UO.IsWaterTile(x:Any, y:Any) -> Integer
```

## Параметри

- `x` — Integer X клітини поточної карти; світова координата, що не екранний піксель.
- `y` — Integer Y клітини поточної карти; світова координата, що не екранний піксель.

## Повертає

Integer Boolean: 1 - знайдений об'єкт, що відповідає умові; 0 — такого об'єкта немає або клітка/картка недоступна.

## Поведінка

- AnyTileAt обходить TNext-ланцюжок завантаженої клітини. Умова IsWaterTile: Land із TileData.IsWet або об'єкт із допустимим static graphic та прапором IsWet.
- Перевірка визначає локальні tiledata/фільтри. Вона не обіцяє наявність ресурсу, що добувається, прохідність, дальність або дозвіл сервера на видобуток.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. IsWaterTile

Перевіряє ознаки клітини за локальними даними картки.

AnyTileAt обходить TNext-ланцюжок завантаженої клітини. Умова IsWaterTile: Land із TileData.IsWet або об'єкт із допустимим static graphic та прапором IsWet.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `IsWaterTile`.

#### 2. IsWaterTile

AnyTileAt обходить TNext-ланцюжок завантаженої клітини. Умова IsWaterTile: Land із TileData.IsWet або об'єкт із допустимим static graphic та прапором IsWet.

Перевірка визначає локальні tiledata/фільтри. Вона не обіцяє наявність ресурсу, що добувається, прохідність, дальність або дозвіл сервера на видобуток.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `IsWaterTile`.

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
    UO.Print(UO.IsWaterTile(UO.GetX(), UO.GetY()))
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
    # AnyTileAt обходить TNext-ланцюжок завантаженої клітини. Умова IsWaterTile: Land з TileData.IsWet
    # або об'єкт із допустимим static graphic та прапором IsWet.

    # AnyTileAt обходить TNext-ланцюжок завантаженої клітини. Умова IsWaterTile: Land із TileData.IsWet або об'єкт із допустимим static graphic та прапором IsWet.
    Dim x = UO.GetX() + 1
    Dim y = UO.GetY()
    If UO.IsWaterTile(x, y) Then
        UO.Print("Local tile predicate matched")
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- AnyTileAt обходить TNext-ланцюжок завантаженої клітини. Умова IsWaterTile: Land із TileData.IsWet або об'єкт із допустимим static graphic та прапором IsWet.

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
    Dim before = UO.IsWaterTile(x, y)
    UO.Wait(500)
    UO.Print(before = UO.IsWaterTile(x, y))
End Sub
```

**Пояснення параметрів і виконання:**

- Перевірка визначає локальні tiledata/фільтри. Вона не обіцяє наявність ресурсу, що добувається, прохідність, дальність або дозвіл сервера на видобуток.

---

[ru](API-UO-IsWaterTile) · [en](API-UO-IsWaterTile-en) · [uk](API-UO-IsWaterTile-uk) · [de](API-UO-IsWaterTile-de) · [fr](API-UO-IsWaterTile-fr) · [it](API-UO-IsWaterTile-it) · [es](API-UO-IsWaterTile-es) · [zh-tw](API-UO-IsWaterTile-zh-tw) · [ja](API-UO-IsWaterTile-ja) · [ko](API-UO-IsWaterTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
