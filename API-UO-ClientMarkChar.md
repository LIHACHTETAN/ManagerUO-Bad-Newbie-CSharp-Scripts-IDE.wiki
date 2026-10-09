# UO.ClientMarkChar

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Обновляет клиентские метки LastTarget и/или LastAttack.

## Точный синтаксис

```text
UO.ClientMarkChar(actionIndex:Any, id:Any) -> Unit
```

## Параметры

- `actionIndex` — Integer: 1 — LastTarget; 2 — LastAttack; 3 — обе. Другие значения печатают ошибку.
- `id` — Serial объекта или поддерживаемое имя self/backpack/lasttarget/сохранённого объекта; числовые строки и 0x-строки разрешаются runtime.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- ClientMarkChar изменяет сохранённые цели, не отправляя атаку и не отвечая на серверный target. Последующие команды могут использовать новую метку.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ClientMarkChar

Обновляет клиентские метки LastTarget и/или LastAttack. В этой стадии вызываются `ClientMarkChar`. ClientMarkChar изменяет сохранённые цели, не отправляя атаку и не отвечая на серверный target. Последующие команды могут использовать новую метку.

```csharp
public void ClientMarkChar(InjectionValue actionIndex, InjectionValue id)
            => bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ClientMarkChar`.

#### 2. ClientMarkChar

Метод `ClientMarkChar` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void ClientMarkChar(int actionIndex, int id) => Invoke(() =>
        {
            if (actionIndex is 1 or 3)
            {
                _world.TargetManager.LastTargetInfo.SetEntity((uint)id);
            }
            if (actionIndex is 2 or 3)
            {
                _world.TargetManager.LastAttack = (uint)id;
            }
            if (actionIndex < 1 || actionIndex > 3)
            {
                Error("UO.ClientMarkChar: ActionIndex must be 1 (LastTarget), 2 (LastAttack), or 3 (both)");
            }
        });
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ClientMarkChar`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Обновить LastTarget

```vb
# Обновить LastTarget
#
# Обновляет клиентские метки LastTarget и/или LastAttack.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Сохранённой целью становится собственный персонаж.

    # Сохранённой целью становится собственный персонаж.
    UO.ClientMarkChar(1,'self')
END SUB
```

**Разбор параметров и выполнения:**

- Сохранённой целью становится собственный персонаж.

### Обновить обе метки

```vb
# Обновить обе метки
#
# Обновляет клиентские метки LastTarget и/или LastAttack.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Последняя цель используется для обеих клиентских меток.

    # Последняя цель используется для обеих клиентских меток.
    VAR target = UO.LastTarget()
    IF UO.Exists(target) THEN
        UO.ClientMarkChar(3,target)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Последняя цель используется для обеих клиентских меток.

### Неверное действие

```vb
# Неверное действие
#
# Обновляет клиентские метки LastTarget и/или LastAttack.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Ноль не входит в набор действий и приводит к сообщению об ошибке.

    # Ноль не входит в набор действий и приводит к сообщению об ошибке.
    UO.ClientMarkChar(0,'self')
END SUB
```

**Разбор параметров и выполнения:**

- Ноль не входит в набор действий и приводит к сообщению об ошибке.

---

[ru](API-UO-ClientMarkChar) · [en](API-UO-ClientMarkChar-en) · [uk](API-UO-ClientMarkChar-uk) · [de](API-UO-ClientMarkChar-de) · [fr](API-UO-ClientMarkChar-fr) · [it](API-UO-ClientMarkChar-it) · [es](API-UO-ClientMarkChar-es) · [zh-tw](API-UO-ClientMarkChar-zh-tw) · [ja](API-UO-ClientMarkChar-ja) · [ko](API-UO-ClientMarkChar-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
