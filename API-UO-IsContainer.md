# UO.IsContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Проверяет флаг Container в tiledata графического типа загруженного предмета.

## Точный синтаксис

```text
UO.IsContainer(ObjID:Any) -> Integer
```

## Параметры

- `ObjID` — Обязательный serial/ID конкретного объекта: Integer, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает.

## Возвращает

Integer 1 — известный предмет имеет признак контейнера в данных его graphic. Integer 0 — такого признака нет, объект является mobile, неизвестен или удалён. Это не количество вещей в контейнере, не признак открытого гампа и не подтверждение доступа к содержимому.

Это логический результат: 1 = TRUE, 0 = FALSE. После VAR result = команда(...) можно писать IF result = TRUE THEN или IF result = 1 THEN; для отрицательного результата — IF result = FALSE THEN или IF result = 0 THEN. TRUE/FALSE пишутся без кавычек. Вызовите команду один раз и сохраните результат: повторный вызов может повторить действие или прочитать уже изменившееся состояние.

## Поведение

- Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.
- Результат относится к моменту чтения. После WAIT или другого действия объект и его флаги могут измениться.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Проверяет флаг Container в tiledata графического типа загруженного предмета.

Зарегистрированные формы:
```text
UO.IsContainer(ObjID:Any) -> Integer
```

Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.

Проверенный фрагмент C#:
```csharp
case "iscontainer": return new InjectionValue(bridge.IsContainer(Arg(0)));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. IsContainer

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Результат относится к моменту чтения. После WAIT или другого действия объект и его флаги могут измениться.

Проверенный фрагмент C#:
```csharp
public int IsContainer(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.ItemData.IsContainer == true ? 1 : 0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `IsContainer`.

Integer 1 — известный предмет имеет признак контейнера в данных его graphic. Integer 0 — такого признака нет, объект является mobile, неизвестен или удалён. Это не количество вещей в контейнере, не признак открытого гампа и не подтверждение доступа к содержимому.


## Примеры

### Проверить последний использованный предмет

```vb
# Проверить последний использованный предмет
#
# Проверяет флаг Container в tiledata графического типа загруженного предмета.
#
# Integer 1 — известный предмет имеет признак контейнера в данных его graphic. Integer 0 —
# такого признака нет, объект является mobile, неизвестен или удалён. Это не количество вещей в
# контейнере, не признак открытого гампа и не подтверждение доступа к содержимому.

SUB Main()
    # item — serial объекта lastobject, а не его type.
    # Команда читает только признак контейнера и не открывает его.

    VAR item = UO.GetSerial('lastobject')
    IF UO.IsContainer(item) THEN
        UO.Print('Known container: ' + item)
    ELSE
        UO.Print('Not a known container')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- item — serial объекта lastobject, а не его type.
- Команда читает только признак контейнера и не открывает его.

### Выбрать контейнер перед поиском

```vb
# Выбрать контейнер перед поиском
#
# Проверяет флаг Container в tiledata графического типа загруженного предмета.
#
# Integer 1 — известный предмет имеет признак контейнера в данных его graphic. Integer 0 —
# такого признака нет, объект является mobile, неизвестен или удалён. Это не количество вещей в
# контейнере, не признак открытого гампа и не подтверждение доступа к содержимому.

SUB Main()
    # bag должен быть выбран заранее и содержимое должно быть известно клиенту.
    # FindType получает type золота, любой hue и serial контейнера. Пустой результат не доказывает,
    # что серверный контейнер пуст.

    VAR bag = UO.GetSerial('lasttarget')
    IF UO.IsContainer(bag) THEN
        VAR found = UO.FindType(0x0EED, -1, bag)
        UO.Print('Known gold item: ' + found)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- bag должен быть выбран заранее и содержимое должно быть известно клиенту.
- FindType получает type золота, любой hue и serial контейнера. Пустой результат не доказывает, что серверный контейнер пуст.

### Отдельно проверить наличие и классификацию

```vb
# Отдельно проверить наличие и классификацию
#
# Проверяет флаг Container в tiledata графического типа загруженного предмета.
#
# Integer 1 — известный предмет имеет признак контейнера в данных его graphic. Integer 0 —
# такого признака нет, объект является mobile, неизвестен или удалён. Это не количество вещей в
# контейнере, не признак открытого гампа и не подтверждение доступа к содержимому.

SUB Main()
    # Exists и IsContainer отвечают на разные вопросы об одном serial.
    # При неподходящих или ещё недоступных tiledata классификация может отличаться от ожидаемой; не
    # используйте её как проверку прав на сундук.

    VAR bag = UO.GetSerial('backpack')
    VAR exists = UO.Exists(bag)
    VAR container = UO.IsContainer(bag)
    UO.Print('Loaded: ' + STR(exists))
    UO.Print('Container flag: ' + STR(container))
END SUB
```

**Разбор параметров и выполнения:**

- Exists и IsContainer отвечают на разные вопросы об одном serial.
- При неподходящих или ещё недоступных tiledata классификация может отличаться от ожидаемой; не используйте её как проверку прав на сундук.

---

[ru](API-UO-IsContainer) · [en](API-UO-IsContainer-en) · [uk](API-UO-IsContainer-uk) · [de](API-UO-IsContainer-de) · [fr](API-UO-IsContainer-fr) · [it](API-UO-IsContainer-it) · [es](API-UO-IsContainer-es) · [zh-tw](API-UO-IsContainer-zh-tw) · [ja](API-UO-IsContainer-ja) · [ko](API-UO-IsContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
