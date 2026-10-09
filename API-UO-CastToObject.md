# UO.CastToObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Ставит ожидающую объектную цель и отправляет заклинание по имени или числовому ID.

## Точный синтаксис

```text
UO.CastToObject(SpellName:Any, ObjID:Any) -> Any
```

## Параметры

- `SpellName` — String с именем заклинания, в том числе underscore вместо пробела, либо числовой ID для bridge.Cast.
- `ObjID` — Serial объекта или поддерживаемое имя self/backpack/lasttarget/сохранённого объекта; числовые строки и 0x-строки разрешаются runtime.

## Возвращает

Integer/логический результат 1 — клиент принял запрос Cast; 0 — запрос отклонён. Успех заклинания сервером не подтверждается.

## Поведение

- Строковая форма идёт через CastAtTarget; числовая форма ставит WaitTargetObject, затем bridge.Cast. При отказе Cast отменяется ожидающая цель. При принятии обновляется ticksSpell.
- Bridge отклоняет неположительный spellId, отсутствие соединения и мёртвого персонажа. Таймер отмечает отправку, а не окончание кастования; результат воздействия на объект зависит от сервера.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Ставит ожидающую объектную цель и отправляет заклинание по имени или числовому ID. В этой стадии вызываются `Cast`, `CancelTarget`. Строковая форма идёт через CastAtTarget; числовая форма ставит WaitTargetObject, затем bridge.Cast. При отказе Cast отменяется ожидающая цель. При принятии обновляется ticksSpell. Bridge отклоняет неположительный spellId, отсутствие соединения и мёртвого персонажа. Таймер отмечает отправку, а не окончание кастования; результат воздействия на объект зависит от сервера.

```csharp
case "casttoobject":
                    if (arguments[0].Kind == InjectionValueKind.String)
                        return CastAtTarget(arguments[0], arguments[1]) != 0 ? InjectionValue.True : InjectionValue.False;

                    WaitTargetObject(Arg(1));
                    int castAccepted = bridge.Cast(Arg(0));
                    if (castAccepted != 0)
                    {
                        ticksSpell = Timer();
                        return InjectionValue.True;
                    }

                    bridge.CancelTarget();
                    return InjectionValue.False;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. CastAtTarget

Метод `CastAtTarget` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `Cast`.

```csharp
return CastAtTarget(arguments[0], arguments[1]) != 0 ? InjectionValue.True : InjectionValue.False;

                    WaitTargetObject(Arg(1));
                    int castAccepted = bridge.Cast(Arg(0));
                    if (castAccepted != 0)
                    {
                        ticksSpell = Timer();
                        return InjectionValue.True;
                    }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CastAtTarget`.

#### 3. CastAtTarget

Метод `CastAtTarget` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `Cast`, `CancelTarget`.

```csharp
private int CastAtTarget(InjectionValue spellName, InjectionValue target)
        {
            var spellId = ConvertSpellName((string)spellName);
            if (!spellId.HasValue)
            {
                SystemMessage("Unknown spell name");
                return 0;
            }

            int targetSerial = GetObject(target);
            if (targetSerial <= 0)
            {
                SystemMessage("UO.Cast: invalid target.");
                return 0;
            }

            // The target cursor must be prepared before ClassicUO sends the cast.
            // Fast shards can return the cursor immediately, so queuing it after
            // Cast would intermittently miss the target.
            WaitTargetObject(targetSerial);
            int accepted = bridge.Cast(spellId.Value);
            if (accepted != 0)
                ticksSpell = Timer();
            else
                bridge.CancelTarget();
            return accepted;
        }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CastAtTarget`.

#### 4. Timer

Метод `Timer` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int Timer() => (int)Math.Max(0d, Math.Min(int.MaxValue, timeSource.SinceStart.TotalMilliseconds / 100d));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Timer`.

#### 5. WaitTargetObject

Метод `WaitTargetObject` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void WaitTargetObject(string id) => WaitTargetObject(GetObject(id));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitTargetObject`.

#### 6. WaitTargetObject

Метод `WaitTargetObject` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `WaitTargetObject`.

```csharp
public void WaitTargetObject(int id)
        {
            bridge.WaitTargetObject(id);
            ticksTarget = Timer();
        }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitTargetObject`.

#### 7. WaitTargetObject

Метод `WaitTargetObject` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void WaitTargetObject(string id1, string id2) => WaitTargetObject(GetObject(id1), GetObject(id2));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitTargetObject`.

#### 8. WaitTargetObject

Метод `WaitTargetObject` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `WaitTargetObject`.

```csharp
public void WaitTargetObject(int id1, int id2)
        {
            bridge.WaitTargetObject(id1, id2);
            ticksTarget = Timer();
        }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitTargetObject`.

#### 9. Cast

Метод `Cast` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int Cast(int spellId)
        {
            if (spellId <= 0 || IsOnline() == 0 || Dead() != 0)
                return 0;
            Invoke(() => GameActions.CastSpell(ToClassicUOCastIndex(spellId)));
            return 1;
        }
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Cast`.

#### 10. CancelTarget

Метод `CancelTarget` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `ClearPendingTargets`.

```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `CancelTarget`.

#### 11. WaitTargetObject

Метод `WaitTargetObject` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `QueueTarget`.

```csharp
public void WaitTargetObject(int id) => _manager.QueueTarget((uint)id, _cancellationToken);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `WaitTargetObject`.

#### 12. WaitTargetObject

Метод `WaitTargetObject` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `QueueTarget`.

```csharp
public void WaitTargetObject(int id1, int id2)
        {
            _manager.QueueTarget((uint)id1, _cancellationToken);
            _manager.QueueTarget((uint)id2, _cancellationToken);
        }
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `WaitTargetObject`.

Итог внешней команды: Integer/логический результат 1 — клиент принял запрос Cast; 0 — запрос отклонён. Успех заклинания сервером не подтверждается.


## Примеры

### Лечить себя

```vb
# Лечить себя
#
# Ставит ожидающую объектную цель и отправляет заклинание по имени или числовому ID.
#
# Integer/логический результат 1 — клиент принял запрос Cast; 0 — запрос отклонён. Успех
# заклинания сервером не подтверждается.

SUB Main()
    # Heal ставит self целью следующего серверного курсора.

    # Heal ставит self целью следующего серверного курсора.
    VAR accepted = UO.CastToObject('Heal', 'self')
    UO.Print(STR(accepted))
END SUB
```

**Разбор параметров и выполнения:**

- Heal ставит self целью следующего серверного курсора.

### Числовой ID

```vb
# Числовой ID
#
# Ставит ожидающую объектную цель и отправляет заклинание по имени или числовому ID.
#
# Integer/логический результат 1 — клиент принял запрос Cast; 0 — запрос отклонён. Успех
# заклинания сервером не подтверждается.

SUB Main()
    # Числовая форма передаёт ID 4 клиенту; 1 означает отправку запроса.

    # Числовая форма передаёт ID 4 клиенту; 1 означает отправку запроса.
    VAR accepted = UO.CastToObject(4, UO.Self())
    UO.Print(STR(accepted))
END SUB
```

**Разбор параметров и выполнения:**

- Числовая форма передаёт ID 4 клиенту; 1 означает отправку запроса.

### Проверить выбранный объект

```vb
# Проверить выбранный объект
#
# Ставит ожидающую объектную цель и отправляет заклинание по имени или числовому ID.
#
# Integer/логический результат 1 — клиент принял запрос Cast; 0 — запрос отклонён. Успех
# заклинания сервером не подтверждается.

SUB Main()
    # Локальная проверка существования помогает не использовать отсутствующий lasttarget.

    # Локальная проверка существования помогает не использовать отсутствующий lasttarget.
    VAR target = UO.LastTarget()
    IF UO.Exists(target) THEN
        VAR accepted = UO.CastToObject('Greater Heal', target)
        UO.Print(STR(accepted))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Локальная проверка существования помогает не использовать отсутствующий lasttarget.

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-CastToObject) · [en](API-UO-CastToObject-en) · [uk](API-UO-CastToObject-uk) · [de](API-UO-CastToObject-de) · [fr](API-UO-CastToObject-fr) · [it](API-UO-CastToObject-it) · [es](API-UO-CastToObject-es) · [zh-tw](API-UO-CastToObject-zh-tw) · [ja](API-UO-CastToObject-ja) · [ko](API-UO-CastToObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
