# UO.IsWarMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Проверяет боевую стойку mobile.

## Точный синтаксис

```text
UO.IsWarMode(ObjID:Any) -> Integer
```

## Параметры

- `id` — Обязательный serial/ID конкретного объекта: Integer, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает. Аргумент обязателен; для себя передайте self.
- `ObjID` — Обязательный serial/ID конкретного объекта: Integer, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает. Аргумент обязателен; для себя передайте self.
- `MobID` — Обязательный serial/ID конкретного объекта: Integer, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает. Аргумент обязателен; для себя передайте self.

## Возвращает

Integer 1 — загруженный mobile имеет признак InWarMode. Integer 0 — признак отсутствует, объект не является mobile, неизвестен или удалён. Не сообщает, кого атакует персонаж, и не включает боевой режим. Чтение чужого режима ограничено полученными от сервера данными.

Это логический результат: 1 = TRUE, 0 = FALSE. После VAR result = команда(...) можно писать IF result = TRUE THEN или IF result = 1 THEN; для отрицательного результата — IF result = FALSE THEN или IF result = 0 THEN. TRUE/FALSE пишутся без кавычек. Вызовите команду один раз и сохраните результат: повторный вызов может повторить действие или прочитать уже изменившееся состояние.

## Поведение

- Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.
- Результат относится к моменту чтения. После WAIT или другого действия объект и его флаги могут измениться.
- Не сообщает, кого атакует персонаж, и не включает боевой режим. Чтение чужого режима ограничено полученными от сервера данными.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Проверяет боевую стойку mobile.

Зарегистрированные формы:
```text
UO.IsWarMode(ObjID:Any) -> Integer
```

Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.

Проверенный фрагмент C#:
```csharp
case "iswarmode": return new InjectionValue(arguments.Length > 0 ? bridge.IsWarMode(Arg(0)) : WarMode());
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. WarMode

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Результат относится к моменту чтения. После WAIT или другого действия объект и его флаги могут измениться.

Проверенный фрагмент C#:
```csharp
public void WarMode(int mode) => bridge.WarMode(mode);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WarMode`.

#### 3. WarMode

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Не сообщает, кого атакует персонаж, и не включает боевой режим. Чтение чужого режима ограничено полученными от сервера данными.

Проверенный фрагмент C#:
```csharp
public int WarMode() => bridge.WarMode();
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WarMode`.

#### 4. IsWarMode

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Не сообщает, кого атакует персонаж, и не включает боевой режим. Чтение чужого режима ограничено полученными от сервера данными.

Проверенный фрагмент C#:
```csharp
public int IsWarMode(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.InWarMode == true ? 1 : 0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `IsWarMode`.

#### 5. WarMode

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Не сообщает, кого атакует персонаж, и не включает боевой режим. Чтение чужого режима ограничено полученными от сервера данными.

Проверенный фрагмент C#:
```csharp
public void WarMode(int mode) => Invoke(() =>
        {
            if (_world.Player != null && _world.Player.InWarMode != (mode != 0))
            {
                GameActions.ToggleWarMode(_world.Player);
            }
        });
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `WarMode`.

#### 6. WarMode

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Не сообщает, кого атакует персонаж, и не включает боевой режим. Чтение чужого режима ограничено полученными от сервера данными.

Проверенный фрагмент C#:
```csharp
public int WarMode() => Invoke(() => _world.Player?.InWarMode == true ? 1 : 0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `WarMode`.

Integer 1 — загруженный mobile имеет признак InWarMode. Integer 0 — признак отсутствует, объект не является mobile, неизвестен или удалён. Не сообщает, кого атакует персонаж, и не включает боевой режим. Чтение чужого режима ограничено полученными от сервера данными.


## Примеры

### Проверить собственное состояние

```vb
# Проверить собственное состояние
#
# Проверяет боевую стойку mobile.
#
# Integer 1 — загруженный mobile имеет признак InWarMode. Integer 0 — признак отсутствует,
# объект не является mobile, неизвестен или удалён. Не сообщает, кого атакует персонаж, и не
# включает боевой режим. Чтение чужого режима ограничено полученными от сервера данными.

SUB Main()
    # Аргумент self явно выбирает своего персонажа. state — только 1/0.
    # Не сообщает, кого атакует персонаж, и не включает боевой режим. Чтение чужого режима
    # ограничено полученными от сервера данными.

    VAR state = UO.IsWarMode('self')
    IF state THEN
        UO.Print('Combat stance is active')
    ELSE
        UO.Print('Combat stance is inactive')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Аргумент self явно выбирает своего персонажа. state — только 1/0.
- Не сообщает, кого атакует персонаж, и не включает боевой режим. Чтение чужого режима ограничено полученными от сервера данными.

### Проверить выбранного mobile

```vb
# Проверить выбранного mobile
#
# Проверяет боевую стойку mobile.
#
# Integer 1 — загруженный mobile имеет признак InWarMode. Integer 0 — признак отсутствует,
# объект не является mobile, неизвестен или удалён. Не сообщает, кого атакует персонаж, и не
# включает боевой режим. Чтение чужого режима ограничено полученными от сервера данными.

SUB Main()
    # IsNpc исключает предмет и неизвестный объект. target сохраняет один serial, а не живую ссылку
    # на меняющийся lasttarget.
    # Результат относится к полю InWarMode. Данные обновляются только после получения
    # соответствующего состояния клиентом.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsWarMode(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- IsNpc исключает предмет и неизвестный объект. target сохраняет один serial, а не живую ссылку на меняющийся lasttarget.
- Результат относится к полю InWarMode. Данные обновляются только после получения соответствующего состояния клиентом.

### Сравнить состояние до и после паузы

```vb
# Сравнить состояние до и после паузы
#
# Проверяет боевую стойку mobile.
#
# Integer 1 — загруженный mobile имеет признак InWarMode. Integer 0 — признак отсутствует,
# объект не является mobile, неизвестен или удалён. Не сообщает, кого атакует персонаж, и не
# включает боевой режим. Чтение чужого режима ограничено полученными от сервера данными.

SUB Main()
    # WAIT(500) — пауза в миллисекундах. После неё отдельно проверяется, что mobile ещё существует.
    # Сравниваются два снимка. Промежуточные изменения могут быть пропущены, и это не непрерывная
    # подписка на серверные события.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.IsWarMode(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.IsWarMode(target)
            IF before <> after THEN
                UO.Print('Flag changed: ' + STR(before) + ' -> ' + STR(after))
            END IF
        ELSE
            UO.Print('Mobile left the local world')
        END IF
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- WAIT(500) — пауза в миллисекундах. После неё отдельно проверяется, что mobile ещё существует.
- Сравниваются два снимка. Промежуточные изменения могут быть пропущены, и это не непрерывная подписка на серверные события.

---

[ru](API-UO-IsWarMode) · [en](API-UO-IsWarMode-en) · [uk](API-UO-IsWarMode-uk) · [de](API-UO-IsWarMode-de) · [fr](API-UO-IsWarMode-fr) · [it](API-UO-IsWarMode-it) · [es](API-UO-IsWarMode-es) · [zh-tw](API-UO-IsWarMode-zh-tw) · [ja](API-UO-IsWarMode-ja) · [ko](API-UO-IsWarMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
