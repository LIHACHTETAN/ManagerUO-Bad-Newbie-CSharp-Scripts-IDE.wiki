# UO.GetQuantity

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает количество единиц в одном стеке предмета.

## Точный синтаксис

```text
UO.GetQuantity(ObjID:Any) -> Any
UO.GetQuantity(id:Integer) -> Integer
UO.GetQuantity(id:String) -> Integer
```

## Параметры

- `id` — Serial/ID объекта, а не graphic/type. Число, hex-строка, стандартное имя self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse или имя AddObject. Алиас должен быть установлен; существование проверяется Exists. В зарегистрированной форме без аргументов используется self. Для этой команды id обязателен.
- `ObjID` — Serial/ID объекта, а не graphic/type. Число, hex-строка, стандартное имя self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse или имя AddObject. Алиас должен быть установлен; существование проверяется Exists. В зарегистрированной форме без аргументов используется self. Для этой команды id обязателен.

## Возвращает

Integer — поле Amount конкретного предмета. Стек из 1000 единиц обычно возвращает 1000; одиночный предмет — 1. Для неизвестного serial и для персонажа возвращается 0. Это не число дочерних предметов сундука и не лимит items команды MassMove.

## Поведение

- Читаются последние данные, уже известные клиенту; запрос обновления серверу не отправляется.
- Неизвестный объект и ещё не полученное свойство могут иметь нулевое/пустое значение. Проверяйте Exists и условия конкретного действия.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. GetQuantity

Читает количество единиц в одном стеке предмета. Читаются последние данные, уже известные клиенту; запрос обновления серверу не отправляется. Неизвестный объект и ещё не полученное свойство могут иметь нулевое/пустое значение. Проверяйте Exists и условия конкретного действия.

```csharp
public int GetQuantity(string id) => GetQuantity(GetObject(id));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetQuantity`.

#### 2. GetQuantity

Метод `GetQuantity` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `GetQuantity`.

```csharp
public int GetQuantity(int id) => bridge.GetQuantity(id);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetQuantity`.

#### 3. ExecuteClientApiCompatibility

Метод `ExecuteClientApiCompatibility` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `GetQuantity`.

```csharp
case "getquantity": return new InjectionValue(bridge.GetQuantity(Arg(0)));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 4. GetQuantity

Метод `GetQuantity` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetQuantity(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item && !item.IsDestroyed ? item.Amount : 0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetQuantity`.

Итог внешней команды: Integer — поле Amount конкретного предмета. Стек из 1000 единиц обычно возвращает 1000; одиночный предмет — 1. Для неизвестного serial и для персонажа возвращается 0. Это не число дочерних предметов сундука и не лимит items команды MassMove.


## Примеры

### Посмотреть размер найденной стопки

```vb
# Посмотреть размер найденной стопки
#
# Читает количество единиц в одном стеке предмета.
#
# Integer — поле Amount конкретного предмета. Стек из 1000 единиц обычно возвращает 1000;
# одиночный предмет — 1. Для неизвестного serial и для персонажа возвращается 0. Это не число
# дочерних предметов сундука и не лимит items команды MassMove.

SUB Main()
    # FindType ищет type золота любого цвета в рюкзаке.
    # gold содержит один serial, поэтому amount относится только к одной найденной стопке.

    # FindType ищет type золота любого цвета в рюкзаке.
    VAR gold = UO.FindType(0x0EED, -1, 'backpack')
    IF gold <> '' THEN
        VAR amount = UO.GetQuantity(gold)
        UO.Print('Units in this stack: ' + STR(amount))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- FindType ищет type золота любого цвета в рюкзаке.
- gold содержит один serial, поэтому amount относится только к одной найденной стопке.

### Проверить минимальное количество

```vb
# Проверить минимальное количество
#
# Читает количество единиц в одном стеке предмета.
#
# Integer — поле Amount конкретного предмета. Стек из 1000 единиц обычно возвращает 1000;
# одиночный предмет — 1. Для неизвестного serial и для персонажа возвращается 0. Это не число
# дочерних предметов сундука и не лимит items команды MassMove.

SUB Main()
    # id=sample — последний использованный предмет.
    # 50 означает единицы в данном стеке. Здесь не подсчитываются 50 отдельных items.

    # id=sample — последний использованный предмет.
    VAR sample = UO.GetSerial('lastobject')
    IF UO.Exists(sample) THEN
        IF UO.GetQuantity(sample) >= 50 THEN
            UO.Print('At least 50 units in this item')
        END IF
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- id=sample — последний использованный предмет.
- 50 означает единицы в данном стеке. Здесь не подсчитываются 50 отдельных items.

### Отличить количество стопок от единиц

```vb
# Отличить количество стопок от единиц
#
# Читает количество единиц в одном стеке предмета.
#
# Integer — поле Amount конкретного предмета. Стек из 1000 единиц обычно возвращает 1000;
# одиночный предмет — 1. Для неизвестного serial и для персонажа возвращается 0. Это не число
# дочерних предметов сундука и не лимит items команды MassMove.

SUB Main()
    # FindCount относится к результатам последнего поиска; GetQuantity — к одному serial.
    # Числа могут сильно различаться. MassMove quantity ограничивает целые items, включая стопки.

    # FindCount относится к результатам последнего поиска; GetQuantity — к одному serial.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    VAR stacks = UO.FindCount()
    IF item <> '' THEN
        VAR units = UO.GetQuantity(item)
        UO.Print('Matching items: ' + STR(stacks))
        UO.Print('Units in selected item: ' + STR(units))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- FindCount относится к результатам последнего поиска; GetQuantity — к одному serial.
- Числа могут сильно различаться. MassMove quantity ограничивает целые items, включая стопки.

---

[ru](API-UO-GetQuantity) · [en](API-UO-GetQuantity-en) · [uk](API-UO-GetQuantity-uk) · [de](API-UO-GetQuantity-de) · [fr](API-UO-GetQuantity-fr) · [it](API-UO-GetQuantity-it) · [es](API-UO-GetQuantity-es) · [zh-tw](API-UO-GetQuantity-zh-tw) · [ja](API-UO-GetQuantity-ja) · [ko](API-UO-GetQuantity-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
