# UO.Dye

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Использует переданный предмет окраски; при втором аргументе заранее ставит объектную wait-target.

## Точный синтаксис

```text
UO.Dye(dyeObject:Any) -> Unit
UO.Dye(dyeObject:Any, target:Any) -> Unit
```

## Параметры

- `dyeObject` — Serial объекта или поддерживаемое имя self/backpack/lasttarget/сохранённого объекта; числовые строки и 0x-строки разрешаются runtime.
- `target` — Необязательный объект/serial следующей цели. Без второго аргумента новая цель не ставится.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- Двухаргументная форма сначала вызывает WaitTargetObject(target), затем UseObject(dyeObject). Форма с одним аргументом только использует предмет. Это отправка действий; цвет, право окраски и итог определяются сервером.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteLegacyManualAlias

Использует переданный предмет окраски; при втором аргументе заранее ставит объектную wait-target. В этой стадии вызываются `WaitTargetObject`, `UseObject`, `GetLastObject`. Двухаргументная форма сначала вызывает WaitTargetObject(target), затем UseObject(dyeObject). Форма с одним аргументом только использует предмет. Это отправка действий; цвет, право окраски и итог определяются сервером.

```csharp
case "dye":
                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));
                    bridge.UseObject(Arg(0, bridge.GetLastObject()));
                    break;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. WaitTargetObject

Метод `WaitTargetObject` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `QueueTarget`.

```csharp
public void WaitTargetObject(int id) => _manager.QueueTarget((uint)id, _cancellationToken);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `WaitTargetObject`.

#### 3. WaitTargetObject

Метод `WaitTargetObject` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `QueueTarget`.

```csharp
public void WaitTargetObject(int id1, int id2)
        {
            _manager.QueueTarget((uint)id1, _cancellationToken);
            _manager.QueueTarget((uint)id2, _cancellationToken);
        }
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `WaitTargetObject`.

#### 4. UseObject

Метод `UseObject` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void UseObject(int id) => Invoke(() => GameActions.DoubleClick(_world, (uint)id));
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UseObject`.

#### 5. GetLastObject

Метод `GetLastObject` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetLastObject() => Invoke(() => (int)_world.LastObject);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetLastObject`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Использовать предмет окраски

```vb
# Использовать предмет окраски
#
# Использует переданный предмет окраски; при втором аргументе заранее ставит объектную
# wait-target.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Одноаргументный вызов не задаёт цель.

    # Одноаргументный вызов не задаёт цель.
    VAR dye = UO.LastObject()
    IF UO.Exists(dye) THEN
        UO.Dye(dye)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Одноаргументный вызов не задаёт цель.

### Окрасить выбранную цель

```vb
# Окрасить выбранную цель
#
# Использует переданный предмет окраски; при втором аргументе заранее ставит объектную
# wait-target.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Target ставится перед двойным щелчком по dye.

    # Target ставится перед двойным щелчком по dye.
    VAR dye = UO.LastObject()
    VAR target = UO.LastTarget()
    IF UO.Exists(dye) AND UO.Exists(target) THEN
        UO.Dye(dye,target)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Target ставится перед двойным щелчком по dye.

### Сохранённые имена

```vb
# Сохранённые имена
#
# Использует переданный предмет окраски; при втором аргументе заранее ставит объектную
# wait-target.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Пример использует предварительно сохранённые имена dye и cloth.

    # Пример использует предварительно сохранённые имена dye и cloth.
    IF UO.Exists('dye') AND UO.Exists('cloth') THEN
        UO.Dye('dye','cloth')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Пример использует предварительно сохранённые имена dye и cloth.

---

[ru](API-UO-Dye) · [en](API-UO-Dye-en) · [uk](API-UO-Dye-uk) · [de](API-UO-Dye-de) · [fr](API-UO-Dye-fr) · [it](API-UO-Dye-it) · [es](API-UO-Dye-es) · [zh-tw](API-UO-Dye-zh-tw) · [ja](API-UO-Dye-ja) · [ko](API-UO-Dye-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
