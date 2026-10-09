# UO.CountGround

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Выполняет поиск и суммирует единицы найденных предметов.

## Точный синтаксис

```text
UO.CountGround(type:Any) -> Integer
UO.CountGround(type:Any, color:Any) -> Integer
```

## Параметры

- `type` — Graphic/type предмета (например 0x0EED), не serial. -1 или 0xFFFF — любой type.
- `ObjType` — Graphic/type предмета (например 0x0EED), не serial. -1 или 0xFFFF — любой type.
- `color` — Hue предмета; -1 или 0xFFFF — любой цвет. В Count(type) и CountGround(type) по умолчанию -1.
- `Color` — Hue предмета; -1 или 0xFFFF — любой цвет. В Count(type) и CountGround(type) по умолчанию -1.

## Возвращает

Integer — сумма max(1, Amount) найденных предметов; каждый Mobile добавляет 1. 0 без совпадений. Это число единиц, не число стопок. Одновременно обновляются FindItem, FindCount, FindFullQuantity и GetFoundItems.

## Поведение

- Count с одним или двумя аргументами ищет принадлежащие self предметы, включая экипировку и вложенные сумки. CountGround всегда ищет землю, включая подходящие Mobile, но исключая self.
- Count(type,color,serial) обходит вложенные сумки, CountEx(type,color,serial) — только прямое содержимое. Ограничения FindDistance/FindVertical применяются к земле; Ignore применяется к найденным объектам.
- Результат зависит от уже полученного содержимого контейнеров. Автоматического открытия и серверного запроса полного инвентаря нет.
- В этом Basic CountEx заменяет общий результат поиска так же, как Count. Сохраните UO.GetFoundItems() до подсчёта, если прежний массив ID ещё нужен.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. CountGround

Выполняет поиск и суммирует единицы найденных предметов. Count с одним или двумя аргументами ищет принадлежащие self предметы, включая экипировку и вложенные сумки. CountGround всегда ищет землю, включая подходящие Mobile, но исключая self. Count(type,color,serial) обходит вложенные сумки, CountEx(type,color,serial) — только прямое содержимое. Ограничения FindDistance/FindVertical применяются к земле; Ignore применяется к найденным объектам. Результат зависит от уже полученного содержимого контейнеров. Автоматического открытия и серверного запроса полного инвентаря нет. В этом Basic CountEx заменяет общий результат поиска так же, как Count. Сохраните UO.GetFoundItems() до подсчёта, если прежний массив ID ещё нужен.

```csharp
public int CountGround(InjectionValue type)
            => CountGround(type, new InjectionValue(-1));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CountGround`.

#### 2. CountGround

Метод `CountGround` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `Count`.

```csharp
public int CountGround(InjectionValue type, InjectionValue color)
            => bridge.Count(ResolveType(type), NumberConversions.ToInt(color), 1);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CountGround`.

#### 3. Count

Метод `Count` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. Читается или изменяется состояние `FindDistance`.

```csharp
public int Count(int type, int color, int containerId)
        {
            FindType(type, color, containerId, State.FindDistance, true);
            return _findFullQuantity;
        }
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Count`.

Итог внешней команды: Integer — сумма max(1, Amount) найденных предметов; каждый Mobile добавляет 1. 0 без совпадений. Это число единиц, не число стопок. Одновременно обновляются FindItem, FindCount, FindFullQuantity и GetFoundItems.


## Примеры

### Посчитать единицы золота

```vb
# Посчитать единицы золота
#
# Выполняет поиск и суммирует единицы найденных предметов.
#
# Integer — сумма max(1, Amount) найденных предметов; каждый Mobile добавляет 1. 0 без
# совпадений. Это число единиц, не число стопок. Одновременно обновляются FindItem, FindCount,
# FindFullQuantity и GetFoundItems.

SUB Main()
    # type=0x0EED, color=-1. Область — земля рядом с персонажем.
    # Одна стопка из 1000 даст units=1000, не 1.

    # type=0x0EED, color=-1. Область — земля рядом с персонажем.
    VAR units = UO.CountGround(0x0EED, -1)
    UO.Print('Units: ' + STR(units))
END SUB
```

**Разбор параметров и выполнения:**

- type=0x0EED, color=-1. Область — земля рядом с персонажем.
- Одна стопка из 1000 даст units=1000, не 1.

### Показать единицы и число объектов отдельно

```vb
# Показать единицы и число объектов отдельно
#
# Выполняет поиск и суммирует единицы найденных предметов.
#
# Integer — сумма max(1, Amount) найденных предметов; каждый Mobile добавляет 1. 0 без
# совпадений. Это число единиц, не число стопок. Одновременно обновляются FindItem, FindCount,
# FindFullQuantity и GetFoundItems.

SUB Main()
    # FindCount читается сразу после Count, до другого поиска.
    # Две стопки по 50 дают 2 items и 100 units.

    # FindCount читается сразу после Count, до другого поиска.
    VAR units = UO.CountGround(0x0EED, -1)
    VAR items = UO.FindCount()
    UO.Print(STR(items) + ' items, ' + STR(units) + ' units')
END SUB
```

**Разбор параметров и выполнения:**

- FindCount читается сразу после Count, до другого поиска.
- Две стопки по 50 дают 2 items и 100 units.

### Продолжать только при достаточном количестве

```vb
# Продолжать только при достаточном количестве
#
# Выполняет поиск и суммирует единицы найденных предметов.
#
# Integer — сумма max(1, Amount) найденных предметов; каждый Mobile добавляет 1. 0 без
# совпадений. Это число единиц, не число стопок. Одновременно обновляются FindItem, FindCount,
# FindFullQuantity и GetFoundItems.

SUB Main()
    # 100 — порог единиц в этом примере.
    # Это проверка снимка данных, не резервирование предметов. Между проверкой и переносом
    # количество может измениться.

    # 100 — порог единиц в этом примере.
    VAR units = UO.CountGround(0x0EED, -1)
    IF units >= 100 THEN
        UO.Print('Enough units known to the client')
    ELSE
        UO.Print('Not enough known units')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- 100 — порог единиц в этом примере.
- Это проверка снимка данных, не резервирование предметов. Между проверкой и переносом количество может измениться.

---

[ru](API-UO-CountGround) · [en](API-UO-CountGround-en) · [uk](API-UO-CountGround-uk) · [de](API-UO-CountGround-de) · [fr](API-UO-CountGround-fr) · [it](API-UO-CountGround-it) · [es](API-UO-CountGround-es) · [zh-tw](API-UO-CountGround-zh-tw) · [ja](API-UO-CountGround-ja) · [ko](API-UO-CountGround-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
