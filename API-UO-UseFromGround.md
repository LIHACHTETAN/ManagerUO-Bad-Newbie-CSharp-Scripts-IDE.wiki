# UO.UseFromGround

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Ищет объект заданного graphic на земле/в мире и сразу вызывает его применение. Обычно используется для лежащих рядом предметов, например для открытия рюкзака. Важная особенность этого runtime: поиск основан на FindType и может найти также mobile с таким body; это не строго item-only выборка. Для предметов с явным радиусом и выбором ближайшего используйте UseType(..., ground, ...).

## Точный синтаксис

```text
UO.UseFromGround(type:Any) -> Integer
UO.UseFromGround(type:Any, color:Any) -> Integer
```

## Параметры

- `type` — Обязательный graphic. Например 0x0E75 — рюкзак. Число или числовая hex-строка; отрицательное число/0xFFFF — любой graphic. Значения тела, например 0x0190 (мужчина) и 0x0191 (женщина), могут выбрать mobile; не подставляйте их вместо type предмета. Одновременно два типа этой формой не передаются.
- `color` — Необязательный hue, по умолчанию -1 (любой). Отрицательное число/0xFFFF — любой, 0 — только hue 0. Других параметров нет: container, distance, nearest и maxZ в эту команду не добавляют.

## Возвращает

Integer — serial первого найденного объекта, переданного UseObject, либо 0. Это не число объектов, не graphic и не TRUE/FALSE. Объект может быть найден, но сервер может запретить применение. Проверяйте id <> 0 и отдельно ожидаемый игровой эффект.

## Поведение

- Использует текущие FindDistance и FindVertical, учитывает Ignore. Контейнер поиска фиксирован как ground, вложенное содержимое не обходится. Mobiles исключают self; по жизни/видимости/notoriety отдельного ограничения нет.
- Обновляет FindItem/FindCount/GetFoundItems всеми совпадениями поиска, но применяет только первый результат. Ближайший не гарантирован; предметы мира проверяются раньше mobiles.
- Не подбирает предмет в рюкзак, не перемещает персонажа, не ждёт ответа сервера или окончания target. При отсутствии совпадения печатает сообщение. Для поиска без действия используйте [UO.FindType](API-UO-FindType).

### Внутренние функции: последовательность выполнения

Ниже описана реализация этого движка. Имена внутренних методов не являются дополнительными командами BASIC.

#### 1. UseFromGround

Передаёт type, color, ground=1, default range и recursive=false в bridge.FindType.

Для ненулевого serial вызывает UseObject и возвращает этот serial.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `UseFromGround`.

#### 2. FindType

Сбрасывает Find*, обходит предметы мира, затем mobiles с тем же фильтром.

Регистрирует все совпадения и возвращает первый ID.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindType`.

Следующие помощники временно меняют настройки поиска и восстанавливают их в Finally.


## Примеры

### Открыть лежащий рюкзак стандартного типа

```vb
# Открыть лежащий рюкзак стандартного типа
#
# Ищет объект заданного graphic на земле/в мире и сразу вызывает его применение. Обычно
# используется для лежащих рядом предметов, например для открытия рюкзака. Важная особенность
# этого runtime: поиск основан на FindType и может найти также mobile с таким body; это не
# строго item-only выборка. Для предметов с явным радиусом и выбором ближайшего используйте
# UseType(..., ground, ...).
#
# Integer — serial первого найденного объекта, переданного UseObject, либо 0. Это не число
# объектов, не graphic и не TRUE/FALSE. Объект может быть найден, но сервер может запретить
# применение. Проверяйте id <> 0 и отдельно ожидаемый игровой эффект.

SUB Main()
    # Только type; любой hue. Используются текущие FindDistance/FindVertical. bag — ID первого
    # результата, а не обязательно ближайшего. Содержимое откроется только если сервер разрешит.

    VAR bag = UO.UseFromGround(0x0E75)
    IF bag <> 0 THEN
        UO.AddObject("ground_bag", bag)
    ELSE
        UO.Print("No loaded ground backpack matches the search settings")
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Только type; любой hue. Используются текущие FindDistance/FindVertical. bag — ID первого результата, а не обязательно ближайшего. Содержимое откроется только если сервер разрешит.

### Применить рюкзак нужной окраски рядом на той же высоте

```vb
SUB Main()
    VAR oldDistance = UO.FindDistance()
    VAR oldZ = UO.FindVertical()
    TRY
        UO.FindDistance(2)
        UO.FindVertical(0)
        # 0x0044 — конкретный hue, а не количество и не расстояние.
        VAR bag = UO.UseFromGround(0x0E75, 0x0044)
        IF bag <> 0 THEN
            UO.AddObject("colored_ground_bag", bag)
        END IF
    FINALLY
        UO.FindDistance(oldDistance)
        UO.FindVertical(oldZ)
    END TRY
END SUB
```

**Разбор параметров и выполнения:**

- Поиск ограничен двумя клетками и одинаковой Z. Цвет 0x0044 дан для примера: замените на hue своей вещи. Настройки восстанавливаются даже при ошибке.

### Полная функция с явным радиусом поиска

```vb
FUNCTION OpenGroundBagWithin(radius)
    VAR previous = UO.FindDistance()
    TRY
        UO.FindDistance(radius)
        RETURN UO.UseFromGround(0x0E75, -1)
    FINALLY
        UO.FindDistance(previous)
    END TRY
END FUNCTION

SUB Main()
    VAR selected = OpenGroundBagWithin(2)
    IF selected <> 0 THEN
        # Убрать именно окно этого рюкзака после просмотра, не другой контейнер.
        WAIT(3000)
        UO.CloseClientUIWindow(3, selected)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- radius задаёт FindDistance, а не третий аргумент UseFromGround. 3000 мс — время просмотра примера, не подтверждение открытия; тип окна 3 — контейнер. В Find* остаются результаты этого поиска.

---

[ru](API-UO-UseFromGround) · [en](API-UO-UseFromGround-en) · [uk](API-UO-UseFromGround-uk) · [de](API-UO-UseFromGround-de) · [fr](API-UO-UseFromGround-fr) · [it](API-UO-UseFromGround-it) · [es](API-UO-UseFromGround-es) · [zh-tw](API-UO-UseFromGround-zh-tw) · [ja](API-UO-UseFromGround-ja) · [ko](API-UO-UseFromGround-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
