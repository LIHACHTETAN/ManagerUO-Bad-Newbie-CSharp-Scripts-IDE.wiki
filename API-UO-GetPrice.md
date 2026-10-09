# UO.GetPrice

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает известную клиенту Item.Price для serial предмета.

## Точный синтаксис

```text
UO.GetPrice(ObjID:Any) -> Any
```

## Параметры

- `ObjID` — Serial объекта или поддерживаемое имя self/backpack/lasttarget/сохранённого объекта; числовые строки и 0x-строки разрешаются runtime.

## Возвращает

Integer — unchecked-преобразование uint Item.Price в int. Отсутствующий предмет даёт 0; цены выше 2147483647 отображаются как отрицательное int.

## Поведение

- Команда не запрашивает предложение вендора. Значение зависит от ранее полученных клиентом данных. Ноль может обозначать неизвестную/нулевую цену или отсутствие предмета; для проверки объекта используйте Exists.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Читает известную клиенту Item.Price для serial предмета. В этой стадии вызываются `GetPrice`. Команда не запрашивает предложение вендора. Значение зависит от ранее полученных клиентом данных. Ноль может обозначать неизвестную/нулевую цену или отсутствие предмета; для проверки объекта используйте Exists.

```csharp
case "getprice":
                    return new InjectionValue(bridge.GetPrice(Arg(0)));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetPrice

Метод `GetPrice` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetPrice(int objectId) => Invoke(() => unchecked((int)(_world.Items.Get(unchecked((uint)objectId))?.Price ?? 0u)));
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetPrice`.

Итог внешней команды: Integer — unchecked-преобразование uint Item.Price в int. Отсутствующий предмет даёт 0; цены выше 2147483647 отображаются как отрицательное int.


## Примеры

### Цена выбранного предмета

```vb
# Цена выбранного предмета
#
# Читает известную клиенту Item.Price для serial предмета.
#
# Integer — unchecked-преобразование uint Item.Price в int. Отсутствующий предмет даёт 0; цены
# выше 2147483647 отображаются как отрицательное int.

SUB Main()
    # Результат является кэшированным Item.Price.

    # Результат является кэшированным Item.Price.
    VAR item = UO.LastTarget()
    IF UO.Exists(item) THEN
        VAR price = UO.GetPrice(item)
        UO.Print(STR(price))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Результат является кэшированным Item.Price.

### Нулевой serial

```vb
# Нулевой serial
#
# Читает известную клиенту Item.Price для serial предмета.
#
# Integer — unchecked-преобразование uint Item.Price в int. Отсутствующий предмет даёт 0; цены
# выше 2147483647 отображаются как отрицательное int.

SUB Main()
    # Отсутствующий предмет даёт 0.

    # Отсутствующий предмет даёт 0.
    VAR price = UO.GetPrice(0)
    UO.Print(STR(price))
END SUB
```

**Разбор параметров и выполнения:**

- Отсутствующий предмет даёт 0.

### Снимок цены

```vb
# Снимок цены
#
# Читает известную клиенту Item.Price для serial предмета.
#
# Integer — unchecked-преобразование uint Item.Price в int. Отсутствующий предмет даёт 0; цены
# выше 2147483647 отображаются как отрицательное int.

SUB Main()
    # Только новый вызов перечитывает модель; пауза сама не запрашивает цену.

    # Только новый вызов перечитывает модель; пауза сама не запрашивает цену.
    VAR item = UO.LastTarget()
    VAR before = UO.GetPrice(item)
    WAIT(500)
    VAR after = UO.GetPrice(item)
    UO.Print(STR(before)+' '+STR(after))
END SUB
```

**Разбор параметров и выполнения:**

- Только новый вызов перечитывает модель; пауза сама не запрашивает цену.

---

[ru](API-UO-GetPrice) · [en](API-UO-GetPrice-en) · [uk](API-UO-GetPrice-uk) · [de](API-UO-GetPrice-de) · [fr](API-UO-GetPrice-fr) · [it](API-UO-GetPrice-it) · [es](API-UO-GetPrice-es) · [zh-tw](API-UO-GetPrice-zh-tw) · [ja](API-UO-GetPrice-ja) · [ko](API-UO-GetPrice-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
