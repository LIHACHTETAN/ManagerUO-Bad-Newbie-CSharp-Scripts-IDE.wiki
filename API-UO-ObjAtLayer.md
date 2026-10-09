# UO.ObjAtLayer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Находит предмет на указанном слое экипировки собственного персонажа.

## Точный синтаксис

```text
UO.ObjAtLayer(LayerType:Any) -> Integer
UO.ObjAtLayer(layer:String) -> Any
```

## Параметры

- `layer` — Один обязательный аргумент: число слоя 1..29 или строковое имя из списка ниже. Число 0 и имя Invalid дают 0. Регистр и крайние пробелы имени игнорируются. Неизвестное строковое имя вызывает ошибку скрипта; числовая строка "1" не заменяет число 1.
- `LayerType` — Один обязательный аргумент: число слоя 1..29 или строковое имя из списка ниже. Число 0 и имя Invalid дают 0. Регистр и крайние пробелы имени игнорируются. Неизвестное строковое имя вызывает ошибку скрипта; числовая строка "1" не заменяет число 1.

## Возвращает

Числовая форма возвращает Integer — serial предмета, либо 0 для пустого/недопустимого слоя. Строковая форма возвращает String вида "0x40001001", если предмет найден, иначе Integer 0. Это ID предмета, а не номер слоя, graphic/type или количество. Метаданные Any строковой формы отражают два возможных типа результата.

## Поведение

- Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.
- Результат относится к моменту чтения. После WAIT или другого действия объект и его флаги могут измениться.
- Проверяются данные экипировки self. Команда не открывает сумку, не надевает предмет и не посылает запрос осмотра.
- Числа вне 1..29 дают 0 без преобразования по модулю 256; например, 257 не может выбрать правую руку.
- Все поддерживаемые числовые слои и строковые имена:
- 1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.
- 11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.
- 21 Backpack/Bpack/BackpackLayer; 22 Robe; 23 Skirt; 24 Legs; 25 Mount; 26 ShopBuyRestock/Rstk; 27 ShopBuy/NRstk; 28 ShopSell/Sell; 29 Bank.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ObjAtLayer

Находит предмет на указанном слое экипировки собственного персонажа.

Зарегистрированные формы:
```text
UO.ObjAtLayer(layer:String) -> Any
UO.ObjAtLayer(LayerType:Any) -> Integer
```

Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.

Проверенный фрагмент C#:
```csharp
public InjectionValue ObjAtLayer(string layer)
        {
            var id = bridge.ObjAtLayer(ConvertLayer(layer));
            if (id == 0)
                return InjectionValue.Zero;

            return new InjectionValue("0x" + id.ToString("X8"));
        }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ObjAtLayer`.

#### 2. ExecuteClientApiCompatibility

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Результат относится к моменту чтения. После WAIT или другого действия объект и его флаги могут измениться.

Проверенный фрагмент C#:
```csharp
case "objatlayer":
                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String
                        ? GetObject(ObjAtLayer(Text(0))) : bridge.ObjAtLayer(Arg(0)));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 3. GetObject

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Проверяются данные экипировки self. Команда не открывает сумку, не надевает предмет и не посылает запрос осмотра.

Проверенный фрагмент C#:
```csharp
private int GetObject(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
                return id;
            return -1;
        }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetObject`.

#### 4. GetObject

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Числа вне 1..29 дают 0 без преобразования по модулю 256; например, 257 не может выбрать правую руку.

Проверенный фрагмент C#:
```csharp
public int GetObject(string name)
        {
            if (!TryGetObject(name, out int id))
                return 0;

            return id;
        }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetObject`.

#### 5. GetObject

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Все поддерживаемые числовые слои и строковые имена:

Проверенный фрагмент C#:
```csharp
return GetObject(id);
        }

        private int ConvertClientSearchContainer(InjectionValue value)
        {
            int container;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetObject`.

#### 6. GetObject

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.

Проверенный фрагмент C#:
```csharp
public int GetObject(string id)
        {
            if (Objects.TryGet(id, out var value))
                return value;

            if (NumberConversions.TryStr2Int(id, out value))
                return value;

            return 0;
        }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionRuntime.cs`; функция `GetObject`.

#### 7. ObjAtLayer

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.

Проверенный фрагмент C#:
```csharp
public int ObjAtLayer(int layer) => Invoke(() =>
            layer > (int)Layer.Invalid && layer <= (int)Layer.Bank
                ? (int)(_world.Player?.FindItemByLayer((Layer)layer)?.Serial ?? 0)
                : 0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ObjAtLayer`.

Числовая форма возвращает Integer — serial предмета, либо 0 для пустого/недопустимого слоя. Строковая форма возвращает String вида "0x40001001", если предмет найден, иначе Integer 0. Это ID предмета, а не номер слоя, graphic/type или количество. Метаданные Any строковой формы отражают два возможных типа результата.


## Примеры

### Предмет в правой руке по имени слоя

```vb
# Предмет в правой руке по имени слоя
#
# Находит предмет на указанном слое экипировки собственного персонажа.
#
# Числовая форма возвращает Integer — serial предмета, либо 0 для пустого/недопустимого слоя.
# Строковая форма возвращает String вида "0x40001001", если предмет найден, иначе Integer 0. Это
# ID предмета, а не номер слоя, graphic/type или количество. Метаданные Any строковой формы
# отражают два возможных типа результата.

SUB Main()
    # Rhand выбирает слой 1. При успехе hand — hex-строка; при отсутствии — число 0.
    # STR позволяет вывести оба возможных типа. Результат нельзя принимать за graphic оружия.

    VAR hand = UO.ObjAtLayer('Rhand')
    IF hand <> 0 THEN
        UO.Print('Right hand serial: ' + STR(hand))
    ELSE
        UO.Print('Right hand is empty or unavailable')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Rhand выбирает слой 1. При успехе hand — hex-строка; при отсутствии — число 0.
- STR позволяет вывести оба возможных типа. Результат нельзя принимать за graphic оружия.

### Числовой слой и свойства предмета

```vb
# Числовой слой и свойства предмета
#
# Находит предмет на указанном слое экипировки собственного персонажа.
#
# Числовая форма возвращает Integer — serial предмета, либо 0 для пустого/недопустимого слоя.
# Строковая форма возвращает String вида "0x40001001", если предмет найден, иначе Integer 0. Это
# ID предмета, а не номер слоя, graphic/type или количество. Метаданные Any строковой формы
# отражают два возможных типа результата.

SUB Main()
    # Число 2 выбирает TwoHanded. Эта форма всегда возвращает Integer.
    # Exists проверяет, что предмет доступен для чтения его свойств. GetGraphic возвращает отдельный
    # type.

    VAR item = UO.ObjAtLayer(2)
    IF UO.Exists(item) THEN
        UO.Print('Two-handed layer serial: ' + STR(item))
        UO.Print('Graphic: ' + UO.GetGraphic(item))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Число 2 выбирает TwoHanded. Эта форма всегда возвращает Integer.
- Exists проверяет, что предмет доступен для чтения его свойств. GetGraphic возвращает отдельный type.

### Получить рюкзак и проверить недопустимый слой

```vb
# Получить рюкзак и проверить недопустимый слой
#
# Находит предмет на указанном слое экипировки собственного персонажа.
#
# Числовая форма возвращает Integer — serial предмета, либо 0 для пустого/недопустимого слоя.
# Строковая форма возвращает String вида "0x40001001", если предмет найден, иначе Integer 0. Это
# ID предмета, а не номер слоя, graphic/type или количество. Метаданные Any строковой формы
# отражают два возможных типа результата.

SUB Main()
    # 21 — слой Backpack; результат 0 возможен до загрузки экипировки.
    # 257 за пределами списка и всегда даёт 0. Это не альтернативное обозначение слоя 1.

    VAR bag = UO.ObjAtLayer(21)
    VAR invalid = UO.ObjAtLayer(257)
    UO.Print('Backpack serial: ' + STR(bag))
    UO.Print('Invalid layer: ' + STR(invalid))
END SUB
```

**Разбор параметров и выполнения:**

- 21 — слой Backpack; результат 0 возможен до загрузки экипировки.
- 257 за пределами списка и всегда даёт 0. Это не альтернативное обозначение слоя 1.

---

[ru](API-UO-ObjAtLayer) · [en](API-UO-ObjAtLayer-en) · [uk](API-UO-ObjAtLayer-uk) · [de](API-UO-ObjAtLayer-de) · [fr](API-UO-ObjAtLayer-fr) · [it](API-UO-ObjAtLayer-it) · [es](API-UO-ObjAtLayer-es) · [zh-tw](API-UO-ObjAtLayer-zh-tw) · [ja](API-UO-ObjAtLayer-ja) · [ko](API-UO-ObjAtLayer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
