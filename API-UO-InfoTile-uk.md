# UO.InfoTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Показує інформацію про землю/статичний об'єкт поточної картки.

## Точний синтаксис

```text
UO.InfoTile() -> Unit
UO.InfoTile(x:Any) -> Unit
UO.InfoTile(x:Any, y:Any) -> Unit
```

## Параметри

- `x` — Світова координата X. У формі з одним аргументом Y береться у персонажа.
- `y` — Світова координата Y. Два аргументи задають X/Y; параметрів Z або map цієї команди немає.

## Повертає

Unit — значення, що повертається, немає. Результат не можна присвоїти як serial, graphic/type, кількість або true/false. Інформація виводиться в інтерфейс/журнал, а не повертається до скрипту.

## Поведінка

- Інтерактивна команда без аргументів відкриває приціл для землі/статики; вибір предмета чи персонажа відхиляється. Вибраний тайл відображається у вікні та журналі.
- Звичайний скрипт без аргументів читає персонажа X/Y без прицілу. Координатні форми шукають саме землю (Land) зазначеної клітини: вони не вибирають статичний шар Z.
- У командному режимі знайдена земля з'являється також у вікні. У звичайному скрипті відомості виводяться до журналу. Для читання статичних записів масивом використовуйте GetStaticTileData/GetWorldCell.
- Карта має бути завантажена. За відсутності землі об'єкта, що повертається, немає — виводиться повідомлення.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteLegacyManualAlias

Показує інформацію про землю/статичний об'єкт поточної картки.

Зареєстровані форми:
```text
UO.InfoTile() -> Unit
UO.InfoTile(x:Any) -> Unit
UO.InfoTile(x:Any, y:Any) -> Unit
```

Інтерактивна команда без аргументів відкриває приціл для землі/статики; вибір предмета чи персонажа відхиляється. Вибраний тайл відображається у вікні та журналі.

Перевірений фрагмент C#:
```csharp
case "infotile":
                    if (arguments.Length == 0 && bridge.RequestInteractiveTileInfoTarget() != 0)
                        break;
                    SystemMessage(bridge.GetTileInfoText(
                        arguments.Length > 0 ? Arg(0) : bridge.GetX(bridge.Self),
                        arguments.Length > 1 ? Arg(1) : bridge.GetY(bridge.Self),
                        bridge.WorldNumber));
                    break;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

#### 2. RequestInteractiveTileInfoTarget

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Звичайний скрипт без аргументів читає персонажа X/Y без прицілу. Координатні форми шукають саме землю (Land) зазначеної клітини: вони не вибирають статичний шар Z.

Перевірений фрагмент C#:
```csharp
public int RequestInteractiveTileInfoTarget()
        {
            if (!_interactiveCommands)
                return 0;

            return Invoke(() =>
            {
                _world.TargetManager.SetTargeting(selected =>
                {
                    bool valid = selected != null && selected is not Entity;
                    string result = valid
                        ? FormatTileInfo(selected, _world.MapIndex)
                        : "UO.InfoTile: select a land or static map tile, not an item or mobile.";
                    if (valid)
                        OpenInteractiveInfoGump("Basic Tile Information", result);
                    PrintInteractiveResult(result);
                }, 0, TargetType.Neutral);
                PrintInteractiveResult("UO.InfoTile: target a land or static map tile.");
                return 1;
            });
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `RequestInteractiveTileInfoTarget`.

#### 3. GetTileInfoText

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

У командному режимі знайдена земля з'являється також у вікні. У звичайному скрипті відомості виводяться до журналу. Для читання статичних записів масивом використовуйте GetStaticTileData/GetWorldCell.

Перевірений фрагмент C#:
```csharp
public string GetTileInfoText(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
                return $"UO.InfoTile: map {map} is not the currently loaded map {_world.MapIndex}.";

            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Land)
                {
                    string result = FormatTileInfo(tile, map);
                    OpenInteractiveInfoGump("Basic Tile Information", result);
                    return result;
                }
            }
            return $"UO.InfoTile: no land tile is available at X={x}, Y={y}, map={map}.";
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetTileInfoText`.

#### 4. GetX

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Карта має бути завантажена. За відсутності землі об'єкта, що повертається, немає — виводиться повідомлення.

Перевірений фрагмент C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetX`.

#### 5. GetY

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Карта має бути завантажена. За відсутності землі об'єкта, що повертається, немає — виводиться повідомлення.

Перевірений фрагмент C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetY`.

Unit — значення, що повертається, немає. Результат не можна присвоїти як serial, graphic/type, кількість або true/false. Інформація виводиться в інтерфейс/журнал, а не повертається до скрипту.


## Приклади

### Земля під персонажем

```vb
# Земля під персонажем
#
# Показує інформацію про землю/статичний об'єкт поточної картки.
#
# Unit — значення, що повертається, немає. Результат не можна присвоїти як serial, graphic/type,
# кількість або true/false. Інформація виводиться в інтерфейс/журнал, а не повертається до скрипту.

SUB Main()
    # Аргументів немає; у процедурі X/Y беруться у персонажа.
    # Це виведення інформації, а не Array чи номер шару.

    UO.InfoTile()
END SUB
```

**Пояснення параметрів і виконання:**

- Аргументів немає; у процедурі X/Y беруться у персонажа.
- Це виведення інформації, а не Array чи номер шару.

### Задана клітина

```vb
# Задана клітина
#
# Показує інформацію про землю/статичний об'єкт поточної картки.
#
# Unit — значення, що повертається, немає. Результат не можна присвоїти як serial, graphic/type,
# кількість або true/false. Інформація виводиться в інтерфейс/журнал, а не повертається до скрипту.

SUB Main()
    # x=1445, y=1690 — клітка поточної картки.
    # Команда описує землю цієї клітини; для статичного об'єкта необхідний інтерактивний вибір чи
    # API читання статики.

    UO.InfoTile(1445, 1690)
END SUB
```

**Пояснення параметрів і виконання:**

- x=1445, y=1690 — клітка поточної картки.
- Команда описує землю цієї клітини; для статичного об'єкта необхідний інтерактивний вибір чи API читання статик.

### Сусідна клітина X

```vb
# Сусідна клітина X
#
# Показує інформацію про землю/статичний об'єкт поточної картки.
#
# Unit — значення, що повертається, немає. Результат не можна присвоїти як serial, graphic/type,
# кількість або true/false. Інформація виводиться в інтерфейс/журнал, а не повертається до скрипту.

SUB Main()
    # Передано лише x; Y залишається координатою персонажа.
    # Висота та map аргументами не задаються.

    VAR x = UO.GetX() + 1
    UO.InfoTile(x)
END SUB
```

**Пояснення параметрів і виконання:**

- Передано лише x; Y залишається координатою персонажа.
- Висота та map аргументами не задаються.

---

[ru](API-UO-InfoTile) · [en](API-UO-InfoTile-en) · [uk](API-UO-InfoTile-uk) · [de](API-UO-InfoTile-de) · [fr](API-UO-InfoTile-fr) · [it](API-UO-InfoTile-it) · [es](API-UO-InfoTile-es) · [zh-tw](API-UO-InfoTile-zh-tw) · [ja](API-UO-InfoTile-ja) · [ko](API-UO-InfoTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
