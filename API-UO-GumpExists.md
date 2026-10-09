# UO.GumpExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Проверяет наличие серверного гампа по одному селектору или точной паре serial/GumpID.

## Точный синтаксис

```text
UO.GumpExists(firstId:Any, secondId:Any) -> Integer
UO.GumpExists(id:Any) -> Integer
```

## Параметры

- `id` — Одноаргументная форма: числовой serial, GumpID либо индекс с 0. -1 здесь не выбирает последний гамп.
- `firstId` — Двухаргументная форма: числовой 32-битный serial, включая отрицательный Integer со старшим битом.
- `secondId` — Двухаргументная форма: точный 32-битный GumpID. 0 — точное число, не wildcard. Только -1 переключает обратно на одноаргументную проверку firstId как serial/GumpID/индекса.

## Возвращает

Integer — 1, если соответствующее окно существует сейчас; 0 иначе. Не возвращает индекс, serial или число совпадений.

## Поведение

- Работает с активными серверными гампами. Рюкзак, карта, настройки и другие локальные окна не входят в этот список. Один вызов читает данные в игровом потоке; разные вызовы могут увидеть разные состояния списка.
- Проверка не выбирает окно и не резервирует его. Пара ID проверяется целиком; ID со старшим битом не отключает фильтр.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. GumpExists

Проверяет наличие серверного гампа по одному селектору или точной паре serial/GumpID.

Зарегистрированные формы:
```text
UO.GumpExists(id:Any) -> Integer
UO.GumpExists(firstId:Any, secondId:Any) -> Integer
```

Работает с активными серверными гампами. Рюкзак, карта, настройки и другие локальные окна не входят в этот список. Один вызов читает данные в игровом потоке; разные вызовы могут увидеть разные состояния списка.

Проверенный фрагмент C#:
```csharp
public int GumpExists(InjectionValue id) => bridge.GumpExists(NumberConversions.ToInt(id), -1);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GumpExists`.

#### 2. GumpExists

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Проверка не выбирает окно и не резервирует его. Пара ID проверяется целиком; ID со старшим битом не отключает фильтр.

Проверенный фрагмент C#:
```csharp
public int GumpExists(InjectionValue firstId, InjectionValue secondId)
            => bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GumpExists`.

#### 3. GumpExists

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Проверка не выбирает окно и не резервирует его. Пара ID проверяется целиком; ID со старшим битом не отключает фильтр.

Проверенный фрагмент C#:
```csharp
public int GumpExists(int firstId, int secondId) => Invoke(() =>
        {
            List<Gump> gumps = ServerGumpsUnsafe();
            if (secondId != -1)
            {
                return gumps.Any(g => g.LocalSerial == (uint)firstId && g.ServerSerial == (uint)secondId) ? 1 : 0;
            }
            return gumps.Any(g => g.LocalSerial == (uint)firstId || g.ServerSerial == (uint)firstId)
                || firstId >= 0 && firstId < gumps.Count ? 1 : 0;
        });
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GumpExists`.

Integer — 1, если соответствующее окно существует сейчас; 0 иначе. Не возвращает индекс, serial или число совпадений.


## Примеры

### Проверить известный ID

```vb
# Проверить известный ID
#
# Проверяет наличие серверного гампа по одному селектору или точной паре serial/GumpID.
#
# Integer — 1, если соответствующее окно существует сейчас; 0 иначе. Не возвращает индекс,
# serial или число совпадений.

SUB Main()
    # 0x87654321 — искомый GumpID либо serial. Один аргумент не различает эти пространства ID.

    VAR exists = UO.GumpExists(0x87654321)
    UO.Print(STR(exists))
END SUB
```

**Разбор параметров и выполнения:**

- 0x87654321 — искомый GumpID либо serial. Один аргумент не различает эти пространства ID.

### Проверить точную пару

```vb
# Проверить точную пару
#
# Проверяет наличие серверного гампа по одному селектору или точной паре serial/GumpID.
#
# Integer — 1, если соответствующее окно существует сейчас; 0 иначе. Не возвращает индекс,
# serial или число совпадений.

SUB Main()
    # Первое число — serial, второе — GumpID. Оба отрицательны в знаковом Integer, но сравнение
    # сохраняет все 32 бита.

    VAR exists = UO.GumpExists(0x87654321, 0x98765432)
    IF exists THEN
        UO.Print('Matching pair exists')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Первое число — serial, второе — GumpID. Оба отрицательны в знаковом Integer, но сравнение сохраняет все 32 бита.

### Проверить сохранённые идентификаторы

```vb
# Проверить сохранённые идентификаторы
#
# Проверяет наличие серверного гампа по одному селектору или точной паре serial/GumpID.
#
# Integer — 1, если соответствующее окно существует сейчас; 0 иначе. Не возвращает индекс,
# serial или число совпадений.

SUB Main()
    # info[0]/info[1] принадлежат одному снимку. exists=1 означает наличие пары сейчас; повторно
    # открытое окно с той же парой не отличается от прежнего.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR exists = UO.GumpExists(info[0], info[1])
        UO.Print(STR(exists))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- info[0]/info[1] принадлежат одному снимку. exists=1 означает наличие пары сейчас; повторно открытое окно с той же парой не отличается от прежнего.

---

[ru](API-UO-GumpExists) · [en](API-UO-GumpExists-en) · [uk](API-UO-GumpExists-uk) · [de](API-UO-GumpExists-de) · [fr](API-UO-GumpExists-fr) · [it](API-UO-GumpExists-it) · [es](API-UO-GumpExists-es) · [zh-tw](API-UO-GumpExists-zh-tw) · [ja](API-UO-GumpExists-ja) · [ko](API-UO-GumpExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
