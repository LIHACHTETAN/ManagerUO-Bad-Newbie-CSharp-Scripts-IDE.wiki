# UO.GetFlags

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает битовую маску Entity.Flags из локального известного объекта.

## Точный синтаксис

```text
UO.GetFlags(id:Any) -> Integer
```

## Параметры

- `id` — Serial объекта или поддерживаемое имя self/backpack/lasttarget/сохранённого объекта; числовые строки и 0x-строки разрешаются runtime.

## Возвращает

Integer — исходная Entity.Flags. Неизвестный/отсутствующий Entity возвращает 0; это маска, а не логический результат.

## Поведение

- GetObject разрешает ссылку, затем bridge.World.Get читает Entity.Flags на игровом потоке. Нулевое значение может означать объект без флагов или отсутствие модели; Exists отделяет эти случаи. Команда не запрашивает обновление статуса.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. GetFlags

Читает битовую маску Entity.Flags из локального известного объекта. В этой стадии вызываются `GetFlags`. GetObject разрешает ссылку, затем bridge.World.Get читает Entity.Flags на игровом потоке. Нулевое значение может означать объект без флагов или отсутствие модели; Exists отделяет эти случаи. Команда не запрашивает обновление статуса.

```csharp
public int GetFlags(InjectionValue id) => bridge.GetFlags(GetObject(id));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetFlags`.

#### 2. GetFlags

Метод `GetFlags` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `Get`.

```csharp
public int GetFlags(int id) => Invoke(() => _world.Get((uint)id) is Entity entity ? (int)entity.Flags : 0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetFlags`.

Итог внешней команды: Integer — исходная Entity.Flags. Неизвестный/отсутствующий Entity возвращает 0; это маска, а не логический результат.


## Примеры

### Флаги себя

```vb
# Флаги себя
#
# Читает битовую маску Entity.Flags из локального известного объекта.
#
# Integer — исходная Entity.Flags. Неизвестный/отсутствующий Entity возвращает 0; это маска, а
# не логический результат.

SUB Main()
    # Выводится маска текущего персонажа.

    # Выводится маска текущего персонажа.
    VAR flags = UO.GetFlags('self')
    UO.Print(STR(flags))
END SUB
```

**Разбор параметров и выполнения:**

- Выводится маска текущего персонажа.

### Флаги известной цели

```vb
# Флаги известной цели
#
# Читает битовую маску Entity.Flags из локального известного объекта.
#
# Integer — исходная Entity.Flags. Неизвестный/отсутствующий Entity возвращает 0; это маска, а
# не логический результат.

SUB Main()
    # Проверка Exists отличает отсутствующую модель.

    # Проверка Exists отличает отсутствующую модель.
    VAR id = UO.LastTarget()
    IF UO.Exists(id) THEN
        VAR flags = UO.GetFlags(id)
        UO.Print(STR(flags))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Проверка Exists отличает отсутствующую модель.

### Отсутствующий serial

```vb
# Отсутствующий serial
#
# Читает битовую маску Entity.Flags из локального известного объекта.
#
# Integer — исходная Entity.Flags. Неизвестный/отсутствующий Entity возвращает 0; это маска, а
# не логический результат.

SUB Main()
    # Нулевой serial обычно не соответствует Entity и возвращает 0.

    # Нулевой serial обычно не соответствует Entity и возвращает 0.
    VAR flags = UO.GetFlags(0)
    UO.Print(STR(flags))
END SUB
```

**Разбор параметров и выполнения:**

- Нулевой serial обычно не соответствует Entity и возвращает 0.

---

[ru](API-UO-GetFlags) · [en](API-UO-GetFlags-en) · [uk](API-UO-GetFlags-uk) · [de](API-UO-GetFlags-de) · [fr](API-UO-GetFlags-fr) · [it](API-UO-GetFlags-it) · [es](API-UO-GetFlags-es) · [zh-tw](API-UO-GetFlags-zh-tw) · [ja](API-UO-GetFlags-ja) · [ko](API-UO-GetFlags-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
