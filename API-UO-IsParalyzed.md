# UO.IsParalyzed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Проверяет известный клиенту флаг паралича персонажа.

## Точный синтаксис

```text
UO.IsParalyzed() -> Integer
UO.IsParalyzed(ObjID:Any) -> Integer
```

## Параметры

- `ObjID` — Необязательный serial/ID mobile: число, hex-строка, self, lasttarget либо другое стандартное имя объекта или имя AddObject. Это не graphic/type. Без аргумента используется self. Неизвестное имя разрешается в 0; target не открывается.

## Возвращает

Integer Boolean: 1 = TRUE — загруженный mobile имеет флаг IsParalyzed; 0 = FALSE — флага нет, mobile неизвестен, удалён либо объект является предметом. Это не время паралича и не гарантия возможности движения при результате 0.

## Поведение

- Используйте Paralyzed для проверки флага паралича. Варианты Is/Get, GetParalisa, Frozen и GetLocked читают тот же флаг.
- Команда только читает локальные данные. Она не накладывает и не снимает паралич, не ждёт его окончания и не отправляет запрос обновления серверу.
- Для результата этой проверки условия value = TRUE, value = 1 и IF value равнозначны. TRUE/FALSE пишутся без кавычек. Значение сохраняет смысл флага, а не количества или ID.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. RegisterCharacterGetterAliases

Проверяет известный клиенту флаг паралича персонажа.

Зарегистрированные формы:
```text
UO.IsParalyzed() -> Integer
UO.IsParalyzed(ObjID:Any) -> Integer
```

Используйте Paralyzed для проверки флага паралича. Варианты Is/Get, GetParalisa, Frozen и GetLocked читают тот же флаг.

Проверенный фрагмент C#:
```csharp
            AddState(serial => bridge.GetLocked(serial),
                "Paralyzed", "IsParalyzed", "GetParalyzed",
                "IsParalysed", "GetParalysed", "GetParalisa",
                "Frozen", "IsFrozen", "GetFrozen");
            AddState(serial => bridge.Flying(serial), "Flying", "IsFlying", "GetFlying");
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCharacterGetterAliases`.

#### 2. ExecuteClientApiCompatibility

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Команда только читает локальные данные. Она не накладывает и не снимает паралич, не ждёт его окончания и не отправляет запрос обновления серверу.

Проверенный фрагмент C#:
```csharp
case "isparalyzed": return new InjectionValue(bridge.GetLocked(Arg(0, bridge.Self)));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 3. Dead

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Для результата этой проверки условия value = TRUE, value = 1 и IF value равнозначны. TRUE/FALSE пишутся без кавычек. Значение сохраняет смысл флага, а не количества или ID.

Проверенный фрагмент C#:
```csharp
public int Dead() => Invoke(() => _world.Player?.IsDead == true ? 1 : 0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Dead`.

#### 4. IsDead

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Для результата этой проверки условия value = TRUE, value = 1 и IF value равнозначны. TRUE/FALSE пишутся без кавычек. Значение сохраняет смысл флага, а не количества или ID.

Проверенный фрагмент C#:
```csharp
public int IsDead(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsDead == true ? 1 : 0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `IsDead`.

#### 5. GetHP

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Для результата этой проверки условия value = TRUE, value = 1 и IF value равнозначны. TRUE/FALSE пишутся без кавычек. Значение сохраняет смысл флага, а не количества или ID.

Проверенный фрагмент C#:
```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetHP`.

#### 6. GetMaxHP

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Для результата этой проверки условия value = TRUE, value = 1 и IF value равнозначны. TRUE/FALSE пишутся без кавычек. Значение сохраняет смысл флага, а не количества или ID.

Проверенный фрагмент C#:
```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetMaxHP`.

#### 7. GetX

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Для результата этой проверки условия value = TRUE, value = 1 и IF value равнозначны. TRUE/FALSE пишутся без кавычек. Значение сохраняет смысл флага, а не количества или ID.

Проверенный фрагмент C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetX`.

#### 8. GetY

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Для результата этой проверки условия value = TRUE, value = 1 и IF value равнозначны. TRUE/FALSE пишутся без кавычек. Значение сохраняет смысл флага, а не количества или ID.

Проверенный фрагмент C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetY`.

#### 9. GetZ

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Для результата этой проверки условия value = TRUE, value = 1 и IF value равнозначны. TRUE/FALSE пишутся без кавычек. Значение сохраняет смысл флага, а не количества или ID.

Проверенный фрагмент C#:
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetZ`.

#### 10. GetDir

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Для результата этой проверки условия value = TRUE, value = 1 и IF value равнозначны. TRUE/FALSE пишутся без кавычек. Значение сохраняет смысл флага, а не количества или ID.

Проверенный фрагмент C#:
```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetDir`.

#### 11. GetNotoriety

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Для результата этой проверки условия value = TRUE, value = 1 и IF value равнозначны. TRUE/FALSE пишутся без кавычек. Значение сохраняет смысл флага, а не количества или ID.

Проверенный фрагмент C#:
```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetNotoriety`.

#### 12. Exists

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Для результата этой проверки условия value = TRUE, value = 1 и IF value равнозначны. TRUE/FALSE пишутся без кавычек. Значение сохраняет смысл флага, а не количества или ID.

Проверенный фрагмент C#:
```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Exists`.

#### 13. Hidden

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Для результата этой проверки условия value = TRUE, value = 1 и IF value равнозначны. TRUE/FALSE пишутся без кавычек. Значение сохраняет смысл флага, а не количества или ID.

Проверенный фрагмент C#:
```csharp
public int Hidden(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Hidden`.

#### 14. Poisoned

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Для результата этой проверки условия value = TRUE, value = 1 и IF value равнозначны. TRUE/FALSE пишутся без кавычек. Значение сохраняет смысл флага, а не количества или ID.

Проверенный фрагмент C#:
```csharp
public int Poisoned(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsPoisoned == true ? 1 : 0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Poisoned`.

#### 15. GetLocked

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Для результата этой проверки условия value = TRUE, value = 1 и IF value равнозначны. TRUE/FALSE пишутся без кавычек. Значение сохраняет смысл флага, а не количества или ID.

Проверенный фрагмент C#:
```csharp
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetLocked`.

#### 16. Flying

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Для результата этой проверки условия value = TRUE, value = 1 и IF value равнозначны. TRUE/FALSE пишутся без кавычек. Значение сохраняет смысл флага, а не количества или ID.

Проверенный фрагмент C#:
```csharp
public int Flying(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Flying`.

#### 17. IsMoving

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Для результата этой проверки условия value = TRUE, value = 1 и IF value равнозначны. TRUE/FALSE пишутся без кавычек. Значение сохраняет смысл флага, а не количества или ID.

Проверенный фрагмент C#:
```csharp
public int IsMoving() => Invoke(() => _world.Player != null && (_world.Player.Pathfinder.AutoWalking || _world.Player.Steps.Count > 0) ? 1 : 0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `IsMoving`.

#### 18. IsOnline

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Для результата этой проверки условия value = TRUE, value = 1 и IF value равнозначны. TRUE/FALSE пишутся без кавычек. Значение сохраняет смысл флага, а не количества или ID.

Проверенный фрагмент C#:
```csharp
public int IsOnline() => Invoke(() =>
            _world.InGame && NetClient.Socket.IsConnected ? 1 : 0
        );
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `IsOnline`.

#### 19. GetName

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Для результата этой проверки условия value = TRUE, value = 1 и IF value равнозначны. TRUE/FALSE пишутся без кавычек. Значение сохраняет смысл флага, а не количества или ID.

Проверенный фрагмент C#:
```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetName`.

Integer Boolean: 1 = TRUE — загруженный mobile имеет флаг IsParalyzed; 0 = FALSE — флага нет, mobile неизвестен, удалён либо объект является предметом. Это не время паралича и не гарантия возможности движения при результате 0.


## Примеры

### Проверить себя через TRUE

```vb
# Проверить себя через TRUE
#
# Проверяет известный клиенту флаг паралича персонажа.
#
# Integer Boolean: 1 = TRUE — загруженный mobile имеет флаг IsParalyzed; 0 = FALSE — флага нет,
# mobile неизвестен, удалён либо объект является предметом. Это не время паралича и не гарантия
# возможности движения при результате 0.

SUB Main()
    # Пустые скобки выбирают self. state сохраняет один снимок флага; TRUE — числовая константа 1.
    # Результат FALSE не исключает стену, отсутствие выносливости или другую причину остановки.

    VAR state = UO.IsParalyzed()
    IF state = TRUE THEN
        UO.Print('Paralysis flag is set')
    ELSE
        UO.Print('Paralysis flag is absent or unavailable')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Пустые скобки выбирают self. state сохраняет один снимок флага; TRUE — числовая константа 1.
- Результат FALSE не исключает стену, отсутствие выносливости или другую причину остановки.

### Проверить выбранного mobile

```vb
# Проверить выбранного mobile
#
# Проверяет известный клиенту флаг паралича персонажа.
#
# Integer Boolean: 1 = TRUE — загруженный mobile имеет флаг IsParalyzed; 0 = FALSE — флага нет,
# mobile неизвестен, удалён либо объект является предметом. Это не время паралича и не гарантия
# возможности движения при результате 0.

SUB Main()
    # target сохраняет hex-строку serial последней цели. IsNpc проверяет, что это загруженный
    # mobile, включая игроков.
    # Команда с аргументом читает именно target. Она не выбирает нового персонажа и не меняет
    # lasttarget.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsParalyzed(target)
        UO.Print('Selected mobile paralysis 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- target сохраняет hex-строку serial последней цели. IsNpc проверяет, что это загруженный mobile, включая игроков.
- Команда с аргументом читает именно target. Она не выбирает нового персонажа и не меняет lasttarget.

### Ограниченно подождать снятия паралича

```vb
# Ограниченно подождать снятия паралича
#
# Проверяет известный клиенту флаг паралича персонажа.
#
# Integer Boolean: 1 = TRUE — загруженный mobile имеет флаг IsParalyzed; 0 = FALSE — флага нет,
# mobile неизвестен, удалён либо объект является предметом. Это не время паралича и не гарантия
# возможности движения при результате 0.

SUB Main()
    # Не больше 10 пауз по 100 мс. Каждый вызов без аргумента заново читает self.
    # После цикла отдельно проверяется наличие self. Это наблюдение примерно на секунду плюс
    # исполнение команд, а не гарантированное снятие паралича.

    VAR attempts = 0
    WHILE UO.IsParalyzed() = TRUE AND attempts < 10
        WAIT(100)
        attempts = attempts + 1
    WEND
    IF UO.IsNpc('self') THEN
        IF UO.IsParalyzed() = FALSE THEN
            UO.Print('Paralysis flag is clear')
        ELSE
            UO.Print('Still paralyzed')
        END IF
    ELSE
        UO.Print('Self is unavailable')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Не больше 10 пауз по 100 мс. Каждый вызов без аргумента заново читает self.
- После цикла отдельно проверяется наличие self. Это наблюдение примерно на секунду плюс исполнение команд, а не гарантированное снятие паралича.

---

[ru](API-UO-IsParalyzed) · [en](API-UO-IsParalyzed-en) · [uk](API-UO-IsParalyzed-uk) · [de](API-UO-IsParalyzed-de) · [fr](API-UO-IsParalyzed-fr) · [it](API-UO-IsParalyzed-it) · [es](API-UO-IsParalyzed-es) · [zh-tw](API-UO-IsParalyzed-zh-tw) · [ja](API-UO-IsParalyzed-ja) · [ko](API-UO-IsParalyzed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
