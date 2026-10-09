# UO.ClickOnObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Отправляет одиночный щелчок по объекту через GameActions.SingleClick.

## Точный синтаксис

```text
UO.ClickOnObject(ObjID:Any) -> Unit
```

## Параметры

- `ObjID` — Serial объекта или поддерживаемое имя self/backpack/lasttarget/сохранённого объекта; числовые строки и 0x-строки разрешаются runtime.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- Click разрешает ссылку через ObjectChecked. ClickOnObject сначала использует Arg для serial и вызывает Click(int). Это запрос подписи/информации объекта, а не DoubleClick и не использование предмета. Серверный ответ приходит асинхронно.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Отправляет одиночный щелчок по объекту через GameActions.SingleClick. Click разрешает ссылку через ObjectChecked. ClickOnObject сначала использует Arg для serial и вызывает Click(int). Это запрос подписи/информации объекта, а не DoubleClick и не использование предмета. Серверный ответ приходит асинхронно.

```csharp
case "clickonobject": Click(Arg(0)); return InjectionValue.Unit;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. Click

Метод `Click` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void Click(InjectionValue name) => ObjectChecked(name, id => Click(id));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Click`.

#### 3. Click

Метод `Click` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `Click`.

```csharp
public void Click(int id) => bridge.Click(id);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Click`.

#### 4. Click

Метод `Click` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void Click(int id) => Invoke(() => GameActions.SingleClick(_world, (uint)id));
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Click`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Щёлкнуть по персонажу

```vb
# Щёлкнуть по персонажу
#
# Отправляет одиночный щелчок по объекту через GameActions.SingleClick.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Одиночный щелчок отправляется по self.

    # Одиночный щелчок отправляется по self.
    UO.ClickOnObject('self')
END SUB
```

**Разбор параметров и выполнения:**

- Одиночный щелчок отправляется по self.

### Щёлкнуть по последней цели

```vb
# Щёлкнуть по последней цели
#
# Отправляет одиночный щелчок по объекту через GameActions.SingleClick.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Перед отправкой проверяется локальное существование цели.

    # Перед отправкой проверяется локальное существование цели.
    VAR target = UO.LastTarget()
    IF UO.Exists(target) THEN
        UO.ClickOnObject(target)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Перед отправкой проверяется локальное существование цели.

### Щёлкнуть по рюкзаку

```vb
# Щёлкнуть по рюкзаку
#
# Отправляет одиночный щелчок по объекту через GameActions.SingleClick.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Одиночный щелчок по рюкзаку не открывает его как двойной щелчок.

    # Одиночный щелчок по рюкзаку не открывает его как двойной щелчок.
    VAR bag = UO.Backpack()
    IF bag <> 0 THEN
        UO.ClickOnObject(bag)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Одиночный щелчок по рюкзаку не открывает его как двойной щелчок.

---

[ru](API-UO-ClickOnObject) · [en](API-UO-ClickOnObject-en) · [uk](API-UO-ClickOnObject-uk) · [de](API-UO-ClickOnObject-de) · [fr](API-UO-ClickOnObject-fr) · [it](API-UO-ClickOnObject-it) · [es](API-UO-ClickOnObject-es) · [zh-tw](API-UO-ClickOnObject-zh-tw) · [ja](API-UO-ClickOnObject-ja) · [ko](API-UO-ClickOnObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
