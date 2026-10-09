# UO.ConvertIntegerToFlags

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Разбирает числовую маску tile flags в массив имён перечисления TileFlag.

## Точный синтаксис

```text
UO.ConvertIntegerToFlags(Group:Any, Value:Any) -> Any
```

## Параметры

- `Group` — Integer: только 1 или 2 включают преобразование; любое другое значение даёт пустой массив.
- `Value` — Маска, которую Arg преобразует в знаковый 32-битный Integer, затем bridge приводит к ulong. Для высоких 64-битных флагов эта форма не сохраняет полную маску.

## Возвращает

Array строк с именами ненулевых TileFlag, чьи биты полностью присутствуют в маске. Маска 0 даёт пустой массив.

## Поведение

- Group 1 и 2 используют один и тот же Enum.GetValues<TileFlag>, а не разные каталоги. Это локальное преобразование маски; данные tiledata не запрашиваются.
- API-регистрация использует Any, но диспетчер Arg(1) передаёт int. Отрицательный int sign-extends при приведении к ulong. GetTileFlags также возвращает лишь младшие 32 бита как signed Integer: эта совместимая пара не предоставляет полный 64-битный контракт tiledata.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Разбирает числовую маску tile flags в массив имён перечисления TileFlag. В этой стадии вызываются `ConvertTileFlags`. Group 1 и 2 используют один и тот же Enum.GetValues<TileFlag>, а не разные каталоги. Это локальное преобразование маски; данные tiledata не запрашиваются. API-регистрация использует Any, но диспетчер Arg(1) передаёт int. Отрицательный int sign-extends при приведении к ulong. GetTileFlags также возвращает лишь младшие 32 бита как signed Integer: эта совместимая пара не предоставляет полный 64-битный контракт tiledata.

```csharp
case "convertintegertoflags":
                    return new InjectionValue(bridge.ConvertTileFlags(Arg(0), Arg(1))
                        .Select(flag => new InjectionValue(flag)).ToArray());
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ConvertTileFlags

Метод `ConvertTileFlags` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public string[] ConvertTileFlags(int group, long value) => Invoke(() =>
        {
            if (group != 1 && group != 2) return Array.Empty<string>();
            ulong flags = unchecked((ulong)value);
            return Enum.GetValues<TileFlag>()
                .Where(flag => flag != 0 && (flags & (ulong)flag) == (ulong)flag)
                .Select(flag => flag.ToString())
                .ToArray();
        });
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ConvertTileFlags`.

Итог внешней команды: Array строк с именами ненулевых TileFlag, чьи биты полностью присутствуют в маске. Маска 0 даёт пустой массив.


## Примеры

### Нулевая маска

```vb
# Нулевая маска
#
# Разбирает числовую маску tile flags в массив имён перечисления TileFlag.
#
# Array строк с именами ненулевых TileFlag, чьи биты полностью присутствуют в маске. Маска 0
# даёт пустой массив.

SUB Main()
    # Ни один ненулевой flag не присутствует в маске 0.

    # Ни один ненулевой flag не присутствует в маске 0.
    VAR flags = UO.ConvertIntegerToFlags(1,0)
    UO.Print(STR(GetArrayLength(flags)))
END SUB
```

**Разбор параметров и выполнения:**

- Ни один ненулевой flag не присутствует в маске 0.

### Маска низшего бита

```vb
# Маска низшего бита
#
# Разбирает числовую маску tile flags в массив имён перечисления TileFlag.
#
# Array строк с именами ненулевых TileFlag, чьи биты полностью присутствуют в маске. Маска 0
# даёт пустой массив.

SUB Main()
    # Массив содержит реальные имена TileFlag выбранной маски.

    # Массив содержит реальные имена TileFlag выбранной маски.
    VAR flags = UO.ConvertIntegerToFlags(2,1)
    FOR i = 0 TO GetArrayLength(flags)-1
        UO.Print(flags[i])
    NEXT
END SUB
```

**Разбор параметров и выполнения:**

- Массив содержит реальные имена TileFlag выбранной маски.

### Неверная группа

```vb
# Неверная группа
#
# Разбирает числовую маску tile flags в массив имён перечисления TileFlag.
#
# Array строк с именами ненулевых TileFlag, чьи биты полностью присутствуют в маске. Маска 0
# даёт пустой массив.

SUB Main()
    # Группа 0 не принята этой командой и возвращает пустой массив.

    # Группа 0 не принята этой командой и возвращает пустой массив.
    VAR flags = UO.ConvertIntegerToFlags(0,1)
    UO.Print(STR(GetArrayLength(flags)))
END SUB
```

**Разбор параметров и выполнения:**

- Группа 0 не принята этой командой и возвращает пустой массив.

---

[ru](API-UO-ConvertIntegerToFlags) · [en](API-UO-ConvertIntegerToFlags-en) · [uk](API-UO-ConvertIntegerToFlags-uk) · [de](API-UO-ConvertIntegerToFlags-de) · [fr](API-UO-ConvertIntegerToFlags-fr) · [it](API-UO-ConvertIntegerToFlags-it) · [es](API-UO-ConvertIntegerToFlags-es) · [zh-tw](API-UO-ConvertIntegerToFlags-zh-tw) · [ja](API-UO-ConvertIntegerToFlags-ja) · [ko](API-UO-ConvertIntegerToFlags-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
