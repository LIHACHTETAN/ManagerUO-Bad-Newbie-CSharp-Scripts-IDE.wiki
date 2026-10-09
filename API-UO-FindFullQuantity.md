# UO.FindFullQuantity

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает общее количество единиц в снимке последнего поиска.

## Точный синтаксис

```text
UO.FindFullQuantity() -> Any
```

## Параметры

Параметров нет.

## Возвращает

Integer — сумма max(1, Amount) найденных предметов; каждый найденный персонаж добавляет 1. 0 без совпадений. Две стопки по 50 дают 100, а FindCount даст 2. Это снимок на момент поиска, не постоянно обновляемая сумма.

## Поведение

- Данные принадлежат последнему обычному поиску этого скрипта. FindType с 1–5 аргументами, FindTypeEx, Count/CountEx/CountGround заменяют результаты. Расширенные фильтрованные команды персонажей не обязаны менять этот снимок.
- Новый поиск без совпадений обнуляет FindItem, FindCount и FindFullQuantity и очищает GetFoundItems. Чтение результата само по себе новый поиск не запускает.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Читает общее количество единиц в снимке последнего поиска. В этой стадии вызываются `FindFullQuantity`. Данные принадлежат последнему обычному поиску этого скрипта. FindType с 1–5 аргументами, FindTypeEx, Count/CountEx/CountGround заменяют результаты. Расширенные фильтрованные команды персонажей не обязаны менять этот снимок. Новый поиск без совпадений обнуляет FindItem, FindCount и FindFullQuantity и очищает GetFoundItems. Чтение результата само по себе новый поиск не запускает.

```csharp
case "findfullquantity": return new InjectionValue(bridge.FindFullQuantity());
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. FindFullQuantity

Метод `FindFullQuantity` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int FindFullQuantity() => _findFullQuantity;
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindFullQuantity`.

Итог внешней команды: Integer — сумма max(1, Amount) найденных предметов; каждый найденный персонаж добавляет 1. 0 без совпадений. Две стопки по 50 дают 100, а FindCount даст 2. Это снимок на момент поиска, не постоянно обновляемая сумма.


## Примеры

### Измерить результат поиска золота

```vb
# Измерить результат поиска золота
#
# Читает общее количество единиц в снимке последнего поиска.
#
# Integer — сумма max(1, Amount) найденных предметов; каждый найденный персонаж добавляет 1. 0
# без совпадений. Две стопки по 50 дают 100, а FindCount даст 2. Это снимок на момент поиска, не
# постоянно обновляемая сумма.

SUB Main()
    # type=0x0EED — золото; color=-1 — любой hue; backpack — только прямое содержимое рюкзака в этой
    # форме FindType.
    # Integer — сумма max(1, Amount) найденных предметов; каждый найденный персонаж добавляет 1. 0
    # без совпадений. Две стопки по 50 дают 100, а FindCount даст 2. Это снимок на момент поиска, не
    # постоянно обновляемая сумма.

    # type=0x0EED — золото; color=-1 — любой hue; backpack — только прямое содержимое рюкзака в этой форме FindType.
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR value = UO.FindFullQuantity()
    UO.Print(STR(value))
END SUB
```

**Разбор параметров и выполнения:**

- type=0x0EED — золото; color=-1 — любой hue; backpack — только прямое содержимое рюкзака в этой форме FindType.
- Integer — сумма max(1, Amount) найденных предметов; каждый найденный персонаж добавляет 1. 0 без совпадений. Две стопки по 50 дают 100, а FindCount даст 2. Это снимок на момент поиска, не постоянно обновляемая сумма.

### Сравнить предметы и единицы

```vb
# Сравнить предметы и единицы
#
# Читает общее количество единиц в снимке последнего поиска.
#
# Integer — сумма max(1, Amount) найденных предметов; каждый найденный персонаж добавляет 1. 0
# без совпадений. Две стопки по 50 дают 100, а FindCount даст 2. Это снимок на момент поиска, не
# постоянно обновляемая сумма.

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
# Читает общее количество единиц в снимке последнего поиска.
#
# Integer — сумма max(1, Amount) найденных предметов; каждый найденный персонаж добавляет 1. 0
# без совпадений. Две стопки по 50 дают 100, а FindCount даст 2. Это снимок на момент поиска, не
# постоянно обновляемая сумма.

SUB Main()
    # Первый type — золото, второй 0x0F7A — отдельный тип реагента. Новая команда меняет общий
    # снимок.
    # saved остаётся числом из первого поиска. Второе чтение относится к реагенту даже при
    # отсутствии совпадений.

    # Первый type — золото, второй 0x0F7A — отдельный тип реагента. Новая команда меняет общий снимок.
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR saved = UO.FindFullQuantity()
    found = UO.FindType(0x0F7A, -1, 'backpack')
    UO.Print('Saved: ' + STR(saved))
    UO.Print('Current: ' + STR(UO.FindFullQuantity()))
END SUB
```

**Разбор параметров и выполнения:**

- Первый type — золото, второй 0x0F7A — отдельный тип реагента. Новая команда меняет общий снимок.
- saved остаётся числом из первого поиска. Второе чтение относится к реагенту даже при отсутствии совпадений.

---

[ru](API-UO-FindFullQuantity) · [en](API-UO-FindFullQuantity-en) · [uk](API-UO-FindFullQuantity-uk) · [de](API-UO-FindFullQuantity-de) · [fr](API-UO-FindFullQuantity-fr) · [it](API-UO-FindFullQuantity-it) · [es](API-UO-FindFullQuantity-es) · [zh-tw](API-UO-FindFullQuantity-zh-tw) · [ja](API-UO-FindFullQuantity-ja) · [ko](API-UO-FindFullQuantity-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
