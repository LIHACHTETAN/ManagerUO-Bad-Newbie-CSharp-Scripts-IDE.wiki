# UO.FindQuantity

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает текущее количество в первом результате поиска.

## Точный синтаксис

```text
UO.FindQuantity() -> Any
```

## Параметры

Параметров нет.

## Возвращает

Integer — текущий Amount предмета с serial FindItem, 1 для существующего персонажа, 0 для отсутствующего/удалённого объекта. Другие найденные стопки не суммируются. В отличие от FindFullQuantity, количество читается из текущего объекта при вызове.

## Поведение

- Данные принадлежат последнему обычному поиску этого скрипта. FindType с 1–5 аргументами, FindTypeEx, Count/CountEx/CountGround заменяют результаты. Расширенные фильтрованные команды персонажей не обязаны менять этот снимок.
- Новый поиск без совпадений обнуляет FindItem, FindCount и FindFullQuantity и очищает GetFoundItems. Чтение результата само по себе новый поиск не запускает.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Читает текущее количество в первом результате поиска. В этой стадии вызываются `FindQuantity`. Данные принадлежат последнему обычному поиску этого скрипта. FindType с 1–5 аргументами, FindTypeEx, Count/CountEx/CountGround заменяют результаты. Расширенные фильтрованные команды персонажей не обязаны менять этот снимок. Новый поиск без совпадений обнуляет FindItem, FindCount и FindFullQuantity и очищает GetFoundItems. Чтение результата само по себе новый поиск не запускает.

```csharp
case "findquantity": return new InjectionValue(bridge.FindQuantity());
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. FindQuantity

Метод `FindQuantity` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int FindQuantity() => Invoke(() =>
        {
            Item item = _world.Items.Get(unchecked((uint)_findItem));
            if (item != null && !item.IsDestroyed)
            {
                return item.Amount;
            }

            Mobile mobile = _world.Mobiles.Get(unchecked((uint)_findItem));
            return mobile != null && !mobile.IsDestroyed ? 1 : 0;
        });
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindQuantity`.

Итог внешней команды: Integer — текущий Amount предмета с serial FindItem, 1 для существующего персонажа, 0 для отсутствующего/удалённого объекта. Другие найденные стопки не суммируются. В отличие от FindFullQuantity, количество читается из текущего объекта при вызове.


## Примеры

### Измерить результат поиска золота

```vb
# Измерить результат поиска золота
#
# Читает текущее количество в первом результате поиска.
#
# Integer — текущий Amount предмета с serial FindItem, 1 для существующего персонажа, 0 для
# отсутствующего/удалённого объекта. Другие найденные стопки не суммируются. В отличие от
# FindFullQuantity, количество читается из текущего объекта при вызове.

SUB Main()
    # type=0x0EED — золото; color=-1 — любой hue; backpack — только прямое содержимое рюкзака в этой
    # форме FindType.
    # Integer — текущий Amount предмета с serial FindItem, 1 для существующего персонажа, 0 для
    # отсутствующего/удалённого объекта. Другие найденные стопки не суммируются. В отличие от
    # FindFullQuantity, количество читается из текущего объекта при вызове.

    # type=0x0EED — золото; color=-1 — любой hue; backpack — только прямое содержимое рюкзака в этой форме FindType.
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR value = UO.FindQuantity()
    UO.Print(STR(value))
END SUB
```

**Разбор параметров и выполнения:**

- type=0x0EED — золото; color=-1 — любой hue; backpack — только прямое содержимое рюкзака в этой форме FindType.
- Integer — текущий Amount предмета с serial FindItem, 1 для существующего персонажа, 0 для отсутствующего/удалённого объекта. Другие найденные стопки не суммируются. В отличие от FindFullQuantity, количество читается из текущего объекта при вызове.

### Сравнить предметы и единицы

```vb
# Сравнить предметы и единицы
#
# Читает текущее количество в первом результате поиска.
#
# Integer — текущий Amount предмета с serial FindItem, 1 для существующего персонажа, 0 для
# отсутствующего/удалённого объекта. Другие найденные стопки не суммируются. В отличие от
# FindFullQuantity, количество читается из текущего объекта при вызове.

SUB Main()
    # Все четыре чтения относятся к одному поиску, пока между ними не вызван другой поиск.
    # Например, две стопки по 50: Items=2, First stack=50, All units=100; First ID содержит
    # уникальный ID одной стопки.

    # Все четыре чтения относятся к одному поиску, пока между ними не вызван другой поиск.
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    UO.Print('Items: ' + STR(UO.FindCount()))
    UO.Print('First stack: ' + STR(UO.FindQuantity()))
    UO.Print('All units: ' + STR(UO.FindFullQuantity()))
    UO.Print('First ID: 0x' + Hex(UO.FindItem()))
END SUB
```

**Разбор параметров и выполнения:**

- Все четыре чтения относятся к одному поиску, пока между ними не вызван другой поиск.
- Например, две стопки по 50: Items=2, First stack=50, All units=100; First ID содержит уникальный ID одной стопки.

### Сохранить результат до следующего поиска

```vb
# Сохранить результат до следующего поиска
#
# Читает текущее количество в первом результате поиска.
#
# Integer — текущий Amount предмета с serial FindItem, 1 для существующего персонажа, 0 для
# отсутствующего/удалённого объекта. Другие найденные стопки не суммируются. В отличие от
# FindFullQuantity, количество читается из текущего объекта при вызове.

SUB Main()
    # Первый type — золото, второй 0x0F7A — отдельный тип реагента. Новая команда меняет общий
    # снимок.
    # saved остаётся числом из первого поиска. Второе чтение относится к реагенту даже при
    # отсутствии совпадений.

    # Первый type — золото, второй 0x0F7A — отдельный тип реагента. Новая команда меняет общий снимок.
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR saved = UO.FindQuantity()
    found = UO.FindType(0x0F7A, -1, 'backpack')
    UO.Print('Saved: ' + STR(saved))
    UO.Print('Current: ' + STR(UO.FindQuantity()))
END SUB
```

**Разбор параметров и выполнения:**

- Первый type — золото, второй 0x0F7A — отдельный тип реагента. Новая команда меняет общий снимок.
- saved остаётся числом из первого поиска. Второе чтение относится к реагенту даже при отсутствии совпадений.

---

[ru](API-UO-FindQuantity) · [en](API-UO-FindQuantity-en) · [uk](API-UO-FindQuantity-uk) · [de](API-UO-FindQuantity-de) · [fr](API-UO-FindQuantity-fr) · [it](API-UO-FindQuantity-it) · [es](API-UO-FindQuantity-es) · [zh-tw](API-UO-FindQuantity-zh-tw) · [ja](API-UO-FindQuantity-ja) · [ko](API-UO-FindQuantity-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
