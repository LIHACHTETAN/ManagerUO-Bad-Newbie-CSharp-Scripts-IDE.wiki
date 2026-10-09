# UO.FindItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает serial первого результата последнего обычного поиска.

## Точный синтаксис

```text
UO.FindItem() -> Any
```

## Параметры

Параметров нет.

## Возвращает

Integer — serial/ID первого найденного объекта, 0 при отсутствии результата. Это числовой serial, тогда как FindType возвращает hex-строку или пустую строку. Не возвращает type.

## Поведение

- Данные принадлежат последнему обычному поиску этого скрипта. FindType с 1–5 аргументами, FindTypeEx, Count/CountEx/CountGround заменяют результаты. Расширенные фильтрованные команды персонажей не обязаны менять этот снимок.
- Новый поиск без совпадений обнуляет FindItem, FindCount и FindFullQuantity и очищает GetFoundItems. Чтение результата само по себе новый поиск не запускает.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Читает serial первого результата последнего обычного поиска. Данные принадлежат последнему обычному поиску этого скрипта. FindType с 1–5 аргументами, FindTypeEx, Count/CountEx/CountGround заменяют результаты. Расширенные фильтрованные команды персонажей не обязаны менять этот снимок. Новый поиск без совпадений обнуляет FindItem, FindCount и FindFullQuantity и очищает GetFoundItems. Чтение результата само по себе новый поиск не запускает.

```csharp
case "finditem": return new InjectionValue(bridge.FindItem);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

Итог внешней команды: Integer — serial/ID первого найденного объекта, 0 при отсутствии результата. Это числовой serial, тогда как FindType возвращает hex-строку или пустую строку. Не возвращает type.


## Примеры

### Измерить результат поиска золота

```vb
# Измерить результат поиска золота
#
# Читает serial первого результата последнего обычного поиска.
#
# Integer — serial/ID первого найденного объекта, 0 при отсутствии результата. Это числовой
# serial, тогда как FindType возвращает hex-строку или пустую строку. Не возвращает type.

SUB Main()
    # type=0x0EED — золото; color=-1 — любой hue; backpack — только прямое содержимое рюкзака в этой
    # форме FindType.
    # Integer — serial/ID первого найденного объекта, 0 при отсутствии результата. Это числовой
    # serial, тогда как FindType возвращает hex-строку или пустую строку. Не возвращает type.

    # type=0x0EED — золото; color=-1 — любой hue; backpack — только прямое содержимое рюкзака в этой форме FindType.
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR value = UO.FindItem()
    UO.Print(STR(value))
END SUB
```

**Разбор параметров и выполнения:**

- type=0x0EED — золото; color=-1 — любой hue; backpack — только прямое содержимое рюкзака в этой форме FindType.
- Integer — serial/ID первого найденного объекта, 0 при отсутствии результата. Это числовой serial, тогда как FindType возвращает hex-строку или пустую строку. Не возвращает type.

### Сравнить предметы и единицы

```vb
# Сравнить предметы и единицы
#
# Читает serial первого результата последнего обычного поиска.
#
# Integer — serial/ID первого найденного объекта, 0 при отсутствии результата. Это числовой
# serial, тогда как FindType возвращает hex-строку или пустую строку. Не возвращает type.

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
# Читает serial первого результата последнего обычного поиска.
#
# Integer — serial/ID первого найденного объекта, 0 при отсутствии результата. Это числовой
# serial, тогда как FindType возвращает hex-строку или пустую строку. Не возвращает type.

SUB Main()
    # Первый type — золото, второй 0x0F7A — отдельный тип реагента. Новая команда меняет общий
    # снимок.
    # saved остаётся числом из первого поиска. Второе чтение относится к реагенту даже при
    # отсутствии совпадений.

    # Первый type — золото, второй 0x0F7A — отдельный тип реагента. Новая команда меняет общий снимок.
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR saved = UO.FindItem()
    found = UO.FindType(0x0F7A, -1, 'backpack')
    UO.Print('Saved: ' + STR(saved))
    UO.Print('Current: ' + STR(UO.FindItem()))
END SUB
```

**Разбор параметров и выполнения:**

- Первый type — золото, второй 0x0F7A — отдельный тип реагента. Новая команда меняет общий снимок.
- saved остаётся числом из первого поиска. Второе чтение относится к реагенту даже при отсутствии совпадений.

---

[ru](API-UO-FindItem) · [en](API-UO-FindItem-en) · [uk](API-UO-FindItem-uk) · [de](API-UO-FindItem-de) · [fr](API-UO-FindItem-fr) · [it](API-UO-FindItem-it) · [es](API-UO-FindItem-es) · [zh-tw](API-UO-FindItem-zh-tw) · [ja](API-UO-FindItem-ja) · [ko](API-UO-FindItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
