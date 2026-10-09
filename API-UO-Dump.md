# UO.Dump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Печатает диагностический снимок известного клиенту объекта.

## Точный синтаксис

```text
UO.Dump() -> Unit
UO.Dump(object:Any) -> Unit
```

## Параметры

- `object` — Необязательный serial/ссылка. Без аргумента используется bridge.LastTarget.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- Сообщение содержит serial как 0xXXXXXXXX, имя, graphic/type, hue и X/Y/Z. Поля читаются из локальной модели; отсутствующий объект даёт пустое имя и нулевые поля. Команда не запрашивает свежие server properties.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteLegacyManualAlias

Печатает диагностический снимок известного клиенту объекта. В этой стадии вызываются `GetName`, `GetGraphics`, `GetColor`, `GetX`, `GetY`, `GetZ`. Сообщение содержит serial как 0xXXXXXXXX, имя, graphic/type, hue и X/Y/Z. Поля читаются из локальной модели; отсутствующий объект даёт пустое имя и нулевые поля. Команда не запрашивает свежие server properties.

```csharp
case "dump":
                {
                    int id = Arg(0, bridge.LastTarget);
                    SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}");
                    break;
                }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. GetName

Метод `GetName` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `Get`.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetName`.

#### 3. GetGraphics

Метод `GetGraphics` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetGraphics`.

#### 4. GetColor

Метод `GetColor` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetColor`.

#### 5. GetX

Метод `GetX` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetX`.

#### 6. GetY

Метод `GetY` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetY`.

#### 7. GetZ

Метод `GetZ` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetZ`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Снимок последней цели

```vb
# Снимок последней цели
#
# Печатает диагностический снимок известного клиенту объекта.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Отсутствующий аргумент означает LastTarget.

    # Отсутствующий аргумент означает LastTarget.
    UO.Dump()
END SUB
```

**Разбор параметров и выполнения:**

- Отсутствующий аргумент означает LastTarget.

### Снимок себя

```vb
# Снимок себя
#
# Печатает диагностический снимок известного клиенту объекта.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Все поля относятся к собственному персонажу.

    # Все поля относятся к собственному персонажу.
    UO.Dump('self')
END SUB
```

**Разбор параметров и выполнения:**

- Все поля относятся к собственному персонажу.

### Снимок проверенного объекта

```vb
# Снимок проверенного объекта
#
# Печатает диагностический снимок известного клиенту объекта.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Проверка Exists отделяет отсутствующую модель от объекта с нулевыми полями.

    # Проверка Exists отделяет отсутствующую модель от объекта с нулевыми полями.
    VAR id = UO.LastTarget()
    IF UO.Exists(id) THEN
        UO.Dump(id)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Проверка Exists отделяет отсутствующую модель от объекта с нулевыми полями.

---

[ru](API-UO-Dump) · [en](API-UO-Dump-en) · [uk](API-UO-Dump-uk) · [de](API-UO-Dump-de) · [fr](API-UO-Dump-fr) · [it](API-UO-Dump-it) · [es](API-UO-Dump-es) · [zh-tw](API-UO-Dump-zh-tw) · [ja](API-UO-Dump-ja) · [ko](API-UO-Dump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
