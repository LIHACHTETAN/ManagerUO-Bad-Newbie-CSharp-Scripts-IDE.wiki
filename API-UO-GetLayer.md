# UO.GetLayer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает фактический слой экипировки предмета и преобразует его в имя слоя Basic.

## Точный синтаксис

```text
UO.GetLayer() -> String
UO.GetLayer(id:Any) -> String
```

## Параметры

- `id` — Serial конкретного объекта либо разрешаемый алиас, например "self", "backpack", "lasttarget" или имя, сохранённое AddObject. Graphic/type сюда не передаётся. В форме без аргументов используется self.

## Возвращает

String — имя слоя, например "Rhand", "Lhand", "Hat", "Bpack" или "Mount". Возвращается первое каноническое имя для номера слоя, поэтому Helmet выводится как "Hat", а Backpack — как "Bpack". Нулевой слой, неизвестный предмет или self дают "Invalid". Неизвестный ненулевой номер форматируется как "0xNN". Это не serial, не graphic и не высота Z.

## Поведение

- Команда читает локальные данные клиента. Она не посылает target и не меняет объект на сервере.
- Число 0 может быть допустимым значением данных. Отсутствие объекта проверяйте Exists(serial), а не только значением его свойства.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. GetLayer

Читает фактический слой экипировки предмета и преобразует его в имя слоя Basic. Команда читает локальные данные клиента. Она не посылает target и не меняет объект на сервере. Число 0 может быть допустимым значением данных. Отсутствие объекта проверяйте Exists(serial), а не только значением его свойства.

```csharp
public string GetLayer() => GetLayer(new InjectionValue(bridge.Self));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetLayer`.

#### 2. GetLayer

Метод `GetLayer` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `GetLayer`.

```csharp
public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetLayer`.

#### 3. GetLayer

Метод `GetLayer` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetLayer(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Layer : 0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetLayer`.

Итог внешней команды: String — имя слоя, например "Rhand", "Lhand", "Hat", "Bpack" или "Mount". Возвращается первое каноническое имя для номера слоя, поэтому Helmet выводится как "Hat", а Backpack — как "Bpack". Нулевой слой, неизвестный предмет или self дают "Invalid". Неизвестный ненулевой номер форматируется как "0xNN". Это не serial, не graphic и не высота Z.


## Примеры

### Определить слой предмета в правой руке

```vb
# Определить слой предмета в правой руке
#
# Читает фактический слой экипировки предмета и преобразует его в имя слоя Basic.
#
# String — имя слоя, например "Rhand", "Lhand", "Hat", "Bpack" или "Mount". Возвращается первое
# каноническое имя для номера слоя, поэтому Helmet выводится как "Hat", а Backpack — как
# "Bpack". Нулевой слой, неизвестный предмет или self дают "Invalid". Неизвестный ненулевой
# номер форматируется как "0xNN". Это не serial, не graphic и не высота Z.

SUB Main()
    # ObjAtLayer("Rhand") выбирает предмет на правой руке; 0 означает пустой слот.
    # GetLayer получает serial найденного предмета и возвращает строку "Rhand".

    # ObjAtLayer("Rhand") выбирает предмет на правой руке; 0 означает пустой слот.
    VAR item = UO.ObjAtLayer('Rhand')
    IF item <> 0 THEN
        VAR layer = UO.GetLayer(item)
        UO.Print(layer)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- ObjAtLayer("Rhand") выбирает предмет на правой руке; 0 означает пустой слот.
- GetLayer получает serial найденного предмета и возвращает строку "Rhand".

### Проверить имя слоя рюкзака

```vb
# Проверить имя слоя рюкзака
#
# Читает фактический слой экипировки предмета и преобразует его в имя слоя Basic.
#
# String — имя слоя, например "Rhand", "Lhand", "Hat", "Bpack" или "Mount". Возвращается первое
# каноническое имя для номера слоя, поэтому Helmet выводится как "Hat", а Backpack — как
# "Bpack". Нулевой слой, неизвестный предмет или self дают "Invalid". Неизвестный ненулевой
# номер форматируется как "0xNN". Это не serial, не graphic и не высота Z.

SUB Main()
    # id="backpack" — serial рюкзака текущего персонажа.
    # Проверяется каноническое имя Bpack, а не алиас Backpack.

    # id="backpack" — serial рюкзака текущего персонажа.
    VAR layer = UO.GetLayer('backpack')
    IF layer = 'Bpack' THEN
        UO.Print('Player backpack layer')
    ELSE
        UO.Print('Layer: ' + layer)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- id="backpack" — serial рюкзака текущего персонажа.
- Проверяется каноническое имя Bpack, а не алиас Backpack.

### Обработать отсутствие экипировки

```vb
# Обработать отсутствие экипировки
#
# Читает фактический слой экипировки предмета и преобразует его в имя слоя Basic.
#
# String — имя слоя, например "Rhand", "Lhand", "Hat", "Bpack" или "Mount". Возвращается первое
# каноническое имя для номера слоя, поэтому Helmet выводится как "Hat", а Backpack — как
# "Bpack". Нулевой слой, неизвестный предмет или self дают "Invalid". Неизвестный ненулевой
# номер форматируется как "0xNN". Это не serial, не graphic и не высота Z.

SUB Main()
    # lastobject должен быть актуальным алиасом предмета.
    # Invalid означает нулевой слой. Само по себе это не доказывает отсутствие предмета: предмет в
    # сумке тоже не экипирован.

    # lastobject должен быть актуальным алиасом предмета.
    VAR layer = UO.GetLayer('lastobject')
    IF layer = 'Invalid' THEN
        UO.Print('No equipment layer')
    ELSE
        UO.Print('Equipment layer: ' + layer)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- lastobject должен быть актуальным алиасом предмета.
- Invalid означает нулевой слой. Само по себе это не доказывает отсутствие предмета: предмет в сумке тоже не экипирован.

---

[ru](API-UO-GetLayer) · [en](API-UO-GetLayer-en) · [uk](API-UO-GetLayer-uk) · [de](API-UO-GetLayer-de) · [fr](API-UO-GetLayer-fr) · [it](API-UO-GetLayer-it) · [es](API-UO-GetLayer-es) · [zh-tw](API-UO-GetLayer-zh-tw) · [ja](API-UO-GetLayer-ja) · [ko](API-UO-GetLayer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
