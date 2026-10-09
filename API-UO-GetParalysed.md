# UO.GetParalysed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Проверяет известный клиенту флаг паралича персонажа.

## Точный синтаксис

```text
UO.GetParalysed() -> Integer
UO.GetParalysed(value:Any) -> Integer
```

## Параметры

- `value` — Необязательный serial/ID mobile: число, hex-строка, self, lasttarget либо другое стандартное имя объекта или имя AddObject. Это не graphic/type. Без аргумента используется self. Неизвестное имя разрешается в 0; target не открывается.

## Возвращает

Integer Boolean: 1 = TRUE — загруженный mobile имеет флаг IsParalyzed; 0 = FALSE — флага нет, mobile неизвестен, удалён либо объект является предметом. Это не время паралича и не гарантия возможности движения при результате 0.

## Поведение

- Используйте Paralyzed для проверки флага паралича. Варианты Is/Get, GetParalisa, Frozen и GetLocked читают тот же флаг.
- Команда только читает локальные данные. Она не накладывает и не снимает паралич, не ждёт его окончания и не отправляет запрос обновления серверу.
- Для результата этой проверки условия value = TRUE, value = 1 и IF value равнозначны. TRUE/FALSE пишутся без кавычек. Значение сохраняет смысл флага, а не количества или ID.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. RegisterCharacterGetterAliases

Проверяет известный клиенту флаг паралича персонажа. Используйте Paralyzed для проверки флага паралича. Варианты Is/Get, GetParalisa, Frozen и GetLocked читают тот же флаг. Команда только читает локальные данные. Она не накладывает и не снимает паралич, не ждёт его окончания и не отправляет запрос обновления серверу. Для результата этой проверки условия value = TRUE, value = 1 и IF value равнозначны. TRUE/FALSE пишутся без кавычек. Значение сохраняет смысл флага, а не количества или ID.

```csharp
void AddInteger(Func<int> getter, params string[] names)
            {
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 0))
                        metadata.Add(new NativeSubrutineDefinition(name, getter));
                    if (!metadata.IntrinsicVariableExists(name))
                        metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter));
                }
            }

void AddState(Func<int, int> getter, params string[] names)
            {
                AddInteger(() => getter(bridge.Self), names);
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 1))
                        metadata.Add(new NativeSubrutineDefinition(name,
                            (Func<InjectionValue, int>)(value => getter(GetObject(value)))));
                }
            }

AddState(serial => bridge.GetLocked(serial),
                "Paralyzed", "IsParalyzed", "GetParalyzed",
                "IsParalysed", "GetParalysed", "GetParalisa",
                "Frozen", "IsFrozen", "GetFrozen");
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCharacterGetterAliases`.

#### 2. GetLocked

Метод `GetLocked` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `Get`.

```csharp
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetLocked`.

Итог внешней команды: Integer Boolean: 1 = TRUE — загруженный mobile имеет флаг IsParalyzed; 0 = FALSE — флага нет, mobile неизвестен, удалён либо объект является предметом. Это не время паралича и не гарантия возможности движения при результате 0.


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

    # Пустые скобки выбирают self. state сохраняет один снимок флага; TRUE — числовая константа 1.
    VAR state = UO.GetParalysed()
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

    # target сохраняет hex-строку serial последней цели. IsNpc проверяет, что это загруженный mobile, включая игроков.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.GetParalysed(target)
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

    # Не больше 10 пауз по 100 мс. Каждый вызов без аргумента заново читает self.
    VAR attempts = 0
    WHILE UO.GetParalysed() = TRUE AND attempts < 10
        WAIT(100)
        attempts = attempts + 1
    WEND
    IF UO.IsNpc('self') THEN
        IF UO.GetParalysed() = FALSE THEN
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

[ru](API-UO-GetParalysed) · [en](API-UO-GetParalysed-en) · [uk](API-UO-GetParalysed-uk) · [de](API-UO-GetParalysed-de) · [fr](API-UO-GetParalysed-fr) · [it](API-UO-GetParalysed-it) · [es](API-UO-GetParalysed-es) · [zh-tw](API-UO-GetParalysed-zh-tw) · [ja](API-UO-GetParalysed-ja) · [ko](API-UO-GetParalysed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
